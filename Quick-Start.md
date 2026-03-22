Two format styles are supported. Choose one based on your use case.
 
| | MessageFormat | MiniMessage |
| --- | --- | --- |
| Argument syntax | `{0}`, `{1}` | `<player_name>` |
| Argument naming | Positional (index) | Named (`@Name`) |
| Adventure style | Traditional | Modern |
 
## MessageFormat
 
### 1. Define the message interface
 
```java
import io.github.namiuni.kotonoha.annotations.Key;
import io.github.namiuni.kotonoha.annotations.Locales;
import io.github.namiuni.kotonoha.annotations.Message;
import net.kyori.adventure.text.Component;
 
public interface ExampleMessages {
 
    @Key("example.welcome")
    @Message(locale = Locales.EN_US, content = "Welcome, {0}!")
    @Message(locale = Locales.JA_JP, content = "ようこそ、{0}!")
    Component welcomeMessage(Component playerName);
}
```
 
- `@Key` — the translation key passed to `TranslatableComponent`.
- `@Message` — the localized string for each locale. Multiple `@Message` annotations on the same method register different locales.
- `{0}` — positional placeholder. Maps to the first method argument.
 
### 2. Register the translation store
 
```java
import io.github.namiuni.kotonoha.translator.KotonohaTranslationStore;
import net.kyori.adventure.key.Key;
import net.kyori.adventure.translation.GlobalTranslator;
import java.text.MessageFormat;
 
Key name = Key.key("your_plugin", "messages");
KotonohaTranslationStore<MessageFormat> store = KotonohaTranslationStore.messageFormat(name);
store.registerInterface(ExampleMessages.class);
 
GlobalTranslator.translator().addSource(store);
```
 
`registerInterface` scans the interface for `@Key` and `@Message` annotations and registers each localized string into the store.
 
### 3. Create the proxy
 
```java
import io.github.namiuni.kotonoha.translatable.message.KotonohaMessage;
import io.github.namiuni.kotonoha.translatable.message.configuration.FormatTypes;
 
ExampleMessages messages = KotonohaMessage.createProxy(ExampleMessages.class, FormatTypes.MESSAGE_FORMAT);
```
 
### 4. Use it
 
```java
Component result = messages.welcomeMessage(player.displayName());
player.sendMessage(result); // Rendered per-viewer locale by Adventure at send time
```
 
## MiniMessage
 
### 1. Define the message interface
 
```java
import io.github.namiuni.kotonoha.annotations.Key;
import io.github.namiuni.kotonoha.annotations.Locales;
import io.github.namiuni.kotonoha.annotations.Message;
import io.github.namiuni.kotonoha.annotations.Name;
import net.kyori.adventure.text.Component;
 
public interface ExampleMessages {
 
    @Key("example.welcome")
    @Message(locale = Locales.EN_US, content = "Welcome, <player_name>!")
    @Message(locale = Locales.JA_JP, content = "ようこそ、<player_name>!")
    Component welcomeMessage(@Name("player_name") Component playerName);
}
```
 
- `@Name` — maps the parameter to a named tag in the MiniMessage string.
- MiniMessage formatting tags (e.g. `<red>`, `<bold>`) can be used freely in `content`.
 
### 2. Register the translation store
 
```java
import io.github.namiuni.kotonoha.translator.KotonohaTranslationStore;
import net.kyori.adventure.key.Key;
import net.kyori.adventure.translation.GlobalTranslator;
 
Key name = Key.key("your_plugin", "messages");
KotonohaTranslationStore<String> store = KotonohaTranslationStore.miniMessage(name);
store.registerInterface(ExampleMessages.class);
 
GlobalTranslator.translator().addSource(store);
```
 
A custom `MiniMessage` instance can be passed if you need strict mode or custom tags:
 
```java
MiniMessage miniMessage = MiniMessage.builder().strict(true).build();
KotonohaTranslationStore<String> store = KotonohaTranslationStore.miniMessage(name, miniMessage);
```
 
### 3. Create the proxy
 
```java
import io.github.namiuni.kotonoha.translatable.message.KotonohaMessage;
import io.github.namiuni.kotonoha.translatable.message.configuration.FormatTypes;
 
ExampleMessages messages = KotonohaMessage.createProxy(ExampleMessages.class, FormatTypes.MINI_MESSAGE);
```
 
### 4. Use it
 
```java
Component result = messages.welcomeMessage(player.displayName());
player.sendMessage(result);
```

## What Happens Internally
 
```
messages.welcomeMessage(player.displayName())
  │
  ├─ @Key("example.welcome")  →  TranslatableComponent key
  ├─ player.displayName()     →  TranslationArgument (adapted by policy)
  │
  └─ Component.translatable("example.welcome", adaptedArgs)
       │
       └─ Adventure renders at send time using the viewer's locale
            via GlobalTranslator → KotonohaTranslationStore
```
 
The proxy never performs translation itself. It only constructs a `TranslatableComponent`. Adventure resolves the actual locale and renders the final text at the point the component is sent to a viewer.
 