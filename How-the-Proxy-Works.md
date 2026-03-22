`KotonohaMessage.createProxy` returns a `java.lang.reflect.Proxy`. Calling any method on it does not perform translation — it constructs a `TranslatableComponent` and returns it. Adventure resolves the locale and renders the text later, at the point the component is sent to a viewer.
 
## What the proxy does on each method call
 
```
messages.welcomeMessage(player.displayName())
    │
    ├─ Read @Key("example.welcome")              → translation key
    ├─ Adapt player.displayName() (Component)    → TranslationArgument
    │
    └─ return Component.translatable("example.welcome", adaptedArgs)
 
         ↓  later, when sent to a player
 
    Adventure GlobalTranslator
        → looks up "example.welcome" for the viewer's locale
        → renders the final text
```
 
## Validation at proxy creation time
 
`createProxy` validates every abstract method before returning the proxy. If a method is missing `@Key`, has an unsupported parameter type, or has an incompatible return type, `KotonohaValidationException` is thrown immediately — not at call time.
 
## Return type
 
By default, proxy methods must return a type that is a supertype of `TranslatableComponent` (e.g. `Component`, `ComponentLike`). To return other types such as `String` or `void`, register a `ComponentTransformer`. See the Javadoc for `ResultComponentTransformationPolicy` for details.
 
## `default` and `Object` methods
 
| Method type | Behaviour |
| --- | --- |
| `default` interface methods | Delegated to the interface's own implementation |
| `Object` methods (`equals`, `hashCode`, `toString`) | Handled directly by the proxy handler |
| All other abstract methods | Processed by the key, argument, and result policies |
 