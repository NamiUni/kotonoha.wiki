`@Key` declares the translation key associated with a proxy interface method.  
The value becomes the key of the `TranslatableComponent` that the proxy returns.
 
```java
@Key("your_plugin.welcome.message")
Component welcomeMessage(Component playerName);
```
 
## `@Key` and `@Message` Work Together
 
`@Key` provides the lookup key; `@Message` provides the localized content stored under that key.
 
```java
@Key("your_plugin.welcome")
@Message(locale = Locales.EN_US, content = "Welcome, {0}!")
@Message(locale = Locales.JA_JP, content = "ようこそ、{0}!")
Component welcomeMessage(Component playerName);
```
 
`KotonohaTranslationStore.registerInterface` reads both annotations and internally calls:
 
```java
store.register("your_plugin.welcome", Locale.US,   /* parsed "Welcome, {0}!"  */);
store.register("your_plugin.welcome", Locale.JAPAN, /* parsed "ようこそ、{0}!" */);
```
 
## Required on Every Abstract Method
 
Every abstract method in a proxied interface must carry `@Key`.  
`createProxy` validates this at proxy creation time and throws `KotonohaValidationException` if any method is missing it.
 
```java
public interface ExampleMessages {
 
    @Key("example.hello")
    @Message(locale = Locales.EN_US, content = "Hello!")
    Component hello();
 
    // Missing @Key → KotonohaValidationException at createProxy time
    Component broken();
}
```
 
`default` methods and methods inherited from `Object` are exempt from this requirement.
 
## Using `@Key` Without `@Message`
 
`@Key` and `@Message` are independent annotations. You can annotate a method with `@Key` alone when translations are loaded externally (e.g. from `.properties` files via `registerAll`) rather than from the interface itself.
 
```java
@Key("your_plugin.motd")
Component motd();
```
 
```java
store.registerAll(Locale.US, path, false); // loads from your_plugin.properties
```
 