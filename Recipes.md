## Use Translator Without the Proxy
 
If you only need to register translations from an annotated interface — without using the proxy — `kotonoha-translator` alone is sufficient.
 
```java
Key name = Key.key("your_plugin", "messages");
KotonohaTranslationStore<MessageFormat> store = KotonohaTranslationStore.messageFormat(name);
store.registerInterface(ExampleMessages.class);
GlobalTranslator.translator().addSource(store);
 
// Use translation keys directly, without a proxy.
Component component = Component.translatable("example.welcome", player.displayName());
player.sendMessage(component);
```
 
`kotonoha-message` is not required in this case.
 
## Manage Messages in `.properties` Files
 
If you want to keep translations in `.properties` files rather than in the interface, annotate methods with `@Key` only and omit `@Message`. The interface acts as a type-safe key registry, and `kotonoha-translator` is not needed.
 
```java
public interface ExampleMessages {
 
    @Key("example.welcome")
    Component welcomeMessage(@Name("player_name") Component playerName);
}
```
 
Load the translations from `.properties` files into any Adventure-compatible `TranslationStore`:
 
```java
// Using Adventure's built-in TranslationStore
TranslationStore<MessageFormat> store = TranslationStore.messageFormat(Key.key("your_plugin", "messages"));
store.registerAll(Locale.US, dataDirectory.resolve("messages_en_US.properties"), false);
GlobalTranslator.translator().addSource(store);
 
ExampleMessages messages = KotonohaMessage.createProxy(ExampleMessages.class, FormatTypes.MESSAGE_FORMAT);
```
 
`KotonohaTranslationStore` also supports `registerAll` if you prefer to use it:
 
```java
KotonohaTranslationStore<MessageFormat> store = KotonohaTranslationStore.messageFormat(name);
store.registerAll(Locale.US, dataDirectory.resolve("messages_en_US.properties"), false);
```
 
## Generate `.properties` Files from the Interface
 
`kotonoha-resourcebundle-generator-processor` generates `.properties` files at compile time from `@Message` annotations. This is useful when you want to ship default translations inside the JAR and also let server admins override them by editing files in the plugin directory.
 
### 1. Add the processor
 
```kotlin
dependencies {
    annotationProcessor("io.github.namiuni:kotonoha-resourcebundle-generator-processor:0.2.0")
}
```
 
### 2. Annotate the interface
 
```java
@ResourceBundle(baseName = "messages")
public interface ExampleMessages {
 
    @Key("example.welcome")
    @Message(locale = Locales.ROOT,  content = "Welcome!")
    @Message(locale = Locales.JA_JP, content = "ようこそ！")
    Component welcomeMessage();
}
```
 
The processor generates `messages.properties` and `messages_ja_JP.properties` inside the JAR at build time. Keys in each file are sorted alphabetically.
 
## Add Custom Argument Types
 
The standard adapter covers common Java and Adventure types. To pass your own types as method arguments, extend it with `toBuilder()`.
 
```java
TranslationArgumentAdapter adapter = TranslationArgumentAdapter.standard()
    .toBuilder()
    .component(Player.class, CommandSender::name)
    .string(World.class, World::getName)
    .build();
 
InvocationConfiguration config = FormatTypes.MESSAGE_FORMAT
    .withArgumentPolicy(TranslationArgumentAdaptationPolicy.messageFormat(adapter));
 
ExampleMessages messages = KotonohaMessage.createProxy(ExampleMessages.class, config);
```
 
## Integrate MiniPlaceholders
 
`kotonoha-message-extra-miniplaceholders` injects a MiniPlaceholders `TagResolver` as an additional argument when a method is annotated with `@WithPlaceholders`.
 
### Setup
 
```kotlin
dependencies {
    compileOnly("io.github.namiuni:kotonoha-message-extra-miniplaceholders:0.2.0")
    compileOnly("io.github.miniplaceholders:miniplaceholders-api:3.1.0")
}
```
 
### Usage
 
```java
public interface ExampleMessages {
 
    @Key("example.status")
    @Message(locale = Locales.EN_US, content = "Online: <server_online>, Hello <player_name>!")
    @WithPlaceholders(PlaceholderScope.GLOBAL)
    Component status(@Name("player_name") Component playerName);
}
```
 
```java
MiniPlaceholdersArgumentPolicy policy = MiniPlaceholdersArgumentPolicy.of(
    TranslationArgumentAdapter.standard(),
    TagNameResolver.annotationNameResolver()
);
 
InvocationConfiguration config = FormatTypes.MINI_MESSAGE
    .withArgumentPolicy(policy);
 
ExampleMessages messages = KotonohaMessage.createProxy(ExampleMessages.class, config);
```
 
If MiniPlaceholders is not loaded at runtime, `@WithPlaceholders` is silently ignored.
 
### Resolving Audience Placeholders with `@Target`
 
`PlaceholderScope.AUDIENCE` and `AUDIENCE_GLOBAL` resolve placeholders relative to a specific audience (e.g. the player receiving the message). To provide that audience, pass it as a method parameter and annotate it with `@Target`.
 
```java
public interface ExampleMessages {
 
    @Key("example.welcome")
    @Message(locale = Locales.EN_US, content = "Welcome! Your ping: <miniplaceholders_player_ping>")
    @WithPlaceholders(PlaceholderScope.AUDIENCE_GLOBAL)
    Component welcome(@Target Player player);
}
```
 
```java
player.sendMessage(messages.welcome(player));
```
 
`@Target` is required here because `Player` is a subtype of `Pointered`, not `Pointered` itself. Without it, the parameter is treated as a regular translation argument instead of the audience context for MiniPlaceholders.
 