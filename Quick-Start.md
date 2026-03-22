This page shows the most common setup: messages defined directly in the interface, registered via `kotonoha-translator`, and sent using a proxy from `kotonoha-message`.
 
Two format styles are available. Choose one.
 
| | MessageFormat | MiniMessage |
| --- | --- | --- |
| Argument syntax | `{0}`, `{1}` (positional) | `<player_name>` (named) |
 
## MessageFormat
 
### 1. Define the interface
 
```java
public interface ExampleMessages {
 
    @Key("example.welcome")
    @Message(locale = Locales.EN_US, content = "Welcome, {0}!")
    @Message(locale = Locales.JA_JP, content = "ようこそ、{0}!")
    Component welcomeMessage(Component playerName);
}
```
 
### 2. Register translations and create the proxy
 
```java
Key name = Key.key("your_plugin", "messages");
KotonohaTranslationStore<MessageFormat> store = KotonohaTranslationStore.messageFormat(name);
store.registerInterface(ExampleMessages.class);
GlobalTranslator.translator().addSource(store);
 
ExampleMessages messages = KotonohaMessage.createProxy(ExampleMessages.class, FormatTypes.MESSAGE_FORMAT);
```
 
### 3. Use it
 
```java
Component message = messages.welcomeMessage(player.displayName());
player.sendMessage(message);
```
 
## MiniMessage
 
### 1. Define the interface
 
```java
public interface ExampleMessages {
 
    @Key("example.welcome")
    @Message(locale = Locales.EN_US, content = "Welcome, <player_name>!")
    @Message(locale = Locales.JA_JP, content = "ようこそ、<player_name>!")
    Component welcomeMessage(@Name("player_name") Component playerName);
}
```
 
`@Name` maps the parameter to the corresponding tag in the message string.
 
### 2. Register translations and create the proxy
 
```java
Key name = Key.key("your_plugin", "messages");
KotonohaTranslationStore<String> store = KotonohaTranslationStore.miniMessage(name);
store.registerInterface(ExampleMessages.class);
GlobalTranslator.translator().addSource(store);
 
ExampleMessages messages = KotonohaMessage.createProxy(ExampleMessages.class, FormatTypes.MINI_MESSAGE);
```
 
### 3. Use it
 
```java
Component message = messages.welcomeMessage(player.displayName());
player.sendMessage(message);
```
 
## What Happens at Send Time
 
The proxy itself does not perform translation. Calling `messages.welcomeMessage(...)` returns a `TranslatableComponent`. Adventure resolves the viewer's locale and renders the final text when the component is sent.
 
For other usage patterns (managing messages in `.properties` files, generating `.properties` at build time, etc.), see [Recipes](Recipes).
 