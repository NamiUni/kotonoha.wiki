Common annotations shared across all Kotonoha modules.  
This module is a transitive dependency of `kotonoha-message` and `kotonoha-translator`, so you generally do not need to add it explicitly.
 
## Annotations
 
### `@Key`
 
Declares the translation key for a proxy interface method.
 
```java
@Key("your_plugin.welcome")
Component welcomeMessage(Component playerName);
```
 
| Element | Type | Description |
| --- | --- | --- |
| `value` | `String` | The translation key |
 
See [Translation Keys](Translation-Keys) for full details.
 
### `@Message`
 
Declares a localized string for a specific locale on a method.  
Repeatable — multiple `@Message` annotations on the same method register different locales.
 
```java
@Key("your_plugin.welcome")
@Message(locale = Locales.EN_US, content = "Welcome!")
@Message(locale = Locales.JA_JP, content = "ようこそ！")
Component welcomeMessage();
```
 
| Element | Type | Default | Description |
| --- | --- | --- | --- |
| `locale` | `Locales` | `Locales.ROOT` | The target locale |
| `content` | `String` | — | The localized message string |
 
### `@Messages`
 
The container annotation for repeatable `@Message`. You do not normally use this directly; the Java compiler generates it automatically when multiple `@Message` annotations are present.
 
```java
// These two forms are equivalent:
 
@Message(locale = Locales.EN_US, content = "Hello")
@Message(locale = Locales.JA_JP, content = "こんにちは")
Component hello();
 
@Messages({
    @Message(locale = Locales.EN_US, content = "Hello"),
    @Message(locale = Locales.JA_JP, content = "こんにちは")
})
Component hello();
```
 
### `@Name`
 
Declares the MiniMessage tag name for a method parameter.  
Required when using `TranslationArgumentAdaptationPolicy.miniMessage()` with the default annotation-based name resolver.
 
```java
@Key("your_plugin.welcome")
@Message(locale = Locales.EN_US, content = "Welcome, <player_name>!")
Component welcomeMessage(@Name("player_name") Component playerName);
```
 
| Element | Type | Description |
| --- | --- | --- |
| `value` | `@TagPattern String` | The tag name used in the MiniMessage string |
 
The value must be a valid MiniMessage tag pattern (lowercase letters, digits, hyphens, underscores).
 
### `@Target`
 
Marks a `Pointered` parameter as the translation target for MiniMessage audience-aware placeholders.
 
```java
@Key("your_plugin.welcome")
@Message(locale = Locales.EN_US, content = "Welcome, <player_name>!")
Component welcomeMessage(@Name("player_name") String name, @Target Player player);
```
 
When a parameter type is exactly `Pointered`, it is automatically treated as the target without `@Target`.  
Use `@Target` explicitly when the parameter type is a subtype of `Pointered` (e.g. `Player`).
 
### `@ResourceBundle`
 
Marks an interface as the source for compile-time `.properties` file generation.  
Processed by `kotonoha-resourcebundle-generator-processor` — has no effect at runtime.
 
```java
@ResourceBundle(baseName = "your_plugin/messages")
public interface ExampleMessages {
    @Key("welcome")
    @Message(locale = Locales.EN_US, content = "Welcome!")
    Component welcomeMessage();
}
```
 
| Element | Type | Description |
| --- | --- | --- |
| `baseName` | `String` | Base path of the generated `.properties` files |
 
See [kotonoha-resourcebundle-generator-processor](kotonoha-resourcebundle-generator-processor) for full details.
 
## `Locales`
 
See [Locales](Locales).
 