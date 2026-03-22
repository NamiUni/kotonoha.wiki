`KotonohaMessage.createProxy` returns a `java.lang.reflect.Proxy` instance backed by `KotonohaInvocationHandler`.  
When you call a method on the proxy, the handler intercepts it and builds a `TranslatableComponent` — no translation happens at this point.
 
## Lifecycle of a Single Method Call
 
```
yourMessages.welcomeMessage(player.displayName())
    │
    ▼
KotonohaInvocationHandler#invoke
    │
    ├─ 1. Resolve key      TranslationKeyResolutionPolicy
    │         └─ reads @Key("example.welcome")  →  "example.welcome"
    │
    ├─ 2. Adapt arguments  TranslationArgumentAdaptationPolicy
    │         └─ player.displayName() (Component)  →  TranslationArgument
    │
    ├─ 3. Build component
    │         └─ Component.translatable("example.welcome", adaptedArgs)
    │
    └─ 4. Transform result  ResultComponentTransformationPolicy
              └─ returns the TranslatableComponent as-is (noOperation)
                 or converts it to another type via ComponentTransformer
 
        ↓  (sent to a player later)
 
Adventure GlobalTranslator
    └─ looks up "example.welcome" in KotonohaTranslationStore
    └─ renders the final text using the viewer's locale
```
 
Translation is performed **lazily by Adventure at send time**, not by the proxy.
 
## Three Policies
 
Every proxy is configured with an `InvocationConfiguration` that bundles three policies.
 
### `TranslationKeyResolutionPolicy`
 
Determines how the translation key (`String`) is obtained from the invoked method.
 
The built-in implementation reads the value of `@Key` on the method.
 
```java
@Key("example.welcome")
Component welcomeMessage(Component playerName);
// → key = "example.welcome"
```
 
### `TranslationArgumentAdaptationPolicy`
 
Determines how each method parameter is converted to a `ComponentLike` for the `TranslatableComponent`.
 
Two built-in styles are provided:
 
| Style | Factory method | Argument type |
| --- | --- | --- |
| MessageFormat | `TranslationArgumentAdaptationPolicy.messageFormat()` | `TranslationArgument` (positional) |
| MiniMessage | `TranslationArgumentAdaptationPolicy.miniMessage()` | Named `Argument` |
 
### `ResultComponentTransformationPolicy`
 
Determines what the proxy method actually returns.
 
| Factory method | Behavior |
| --- | --- |
| `ResultComponentTransformationPolicy.noOperation()` | Returns the `TranslatableComponent` as-is |
| `ResultComponentTransformationPolicy.noOperation(ComponentTransformer)` | Converts it to another type (e.g. `String`) via a registered transformer |
 
## `FormatTypes` — Preset Configurations
 
`FormatTypes` provides two ready-made `InvocationConfiguration` instances.
 
```java
// MessageFormat preset
InvocationConfiguration.of(
    TranslationKeyResolutionPolicy.annotationKeyResolutionPolicy(),
    TranslationArgumentAdaptationPolicy.messageFormat(),
    ResultComponentTransformationPolicy.noOperation()
);
 
// MiniMessage preset
InvocationConfiguration.of(
    TranslationKeyResolutionPolicy.annotationKeyResolutionPolicy(),
    TranslationArgumentAdaptationPolicy.miniMessage(),
    ResultComponentTransformationPolicy.noOperation()
);
```
 
Both are available as constants on `FormatTypes`:
 
```java
KotonohaMessage.createProxy(ExampleMessages.class, FormatTypes.MESSAGE_FORMAT);
KotonohaMessage.createProxy(ExampleMessages.class, FormatTypes.MINI_MESSAGE);
```
 
## Validation at Proxy Creation Time
 
`createProxy` validates every non-default, non-`Object` method against all three policies **before** returning the proxy.  
If validation fails, `KotonohaValidationException` is thrown immediately, not at call time.
 
```java
// Throws KotonohaValidationException if any method is missing @Key,
// has an unsupported parameter type, or has an incompatible return type.
ExampleMessages messages = KotonohaMessage.createProxy(ExampleMessages.class, FormatTypes.MINI_MESSAGE);
```
 
## Default and Object Methods
 
| Method type | Behavior |
| --- | --- |
| `default` interface methods | Delegated to the interface's own implementation via `InvocationHandler.invokeDefault` |
| `Object` methods (`equals`, `hashCode`, `toString`) | Handled directly by the handler; not delegated to policies |
| All other abstract methods | Processed by the three policies |
 