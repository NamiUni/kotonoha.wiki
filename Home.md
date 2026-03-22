# Kotonoha

Kotonoha is an i18n framework for Java projects built on [Adventure](https://github.com/KyoriPowered/adventure).  
It lets you define multilingual messages as methods on a plain Java interface, keeping translation logic out of your plugin code.

## How It Works

```
Interface method call
  → Proxy resolves the translation key (@Key)
  → Proxy adapts method arguments (MessageFormat / MiniMessage)
  → Returns TranslatableComponent
  → Adventure renders it per-viewer locale at send time
```

## Modules

| Module | Description |
|---|---|
| `kotonoha-annotations` | Annotations shared across all modules. |
| `kotonoha-resourcebundle-generator-processor` | Compile-time annotation processor. Generates `.properties` files from annotated interfaces. |
| `kotonoha-message` | Core module. Provides the reflection-based proxy that builds `TranslatableComponent` from interface calls. |
| `kotonoha-message-extra-miniplaceholders` | Optional. Integrates [[MiniPlaceholders](https://github.com/MiniPlaceholders/MiniPlaceholders)](https://github.com/MiniPlaceholders/MiniPlaceholders). |
| `kotonoha-translator` | Registers translations from annotated interfaces into Adventure's `TranslationStore`. |

## Requirements

- Java 21+
- Adventure 4.26.1+

## License

[MIT](https://github.com/NamiUni/kotonoha/blob/main/LICENSE)