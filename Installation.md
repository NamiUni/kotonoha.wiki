## Requirements
 
| Requirement | Version |
| --- | --- |
| Java | 21+ |
| Adventure | 4.26.1+ |
 
---
 
## Adding the Dependency
 
It is recommended to use the BOM to manage versions consistently.
 
### Gradle (Kotlin DSL)
 
```kotlin
dependencies {
    implementation(platform("io.github.namiuni:kotonoha-bom:0.2.0"))
 
    // Core modules (choose what you need)
    implementation("io.github.namiuni:kotonoha-message")
    implementation("io.github.namiuni:kotonoha-translator")
 
    // Optional: MiniPlaceholders integration
    implementation("io.github.namiuni:kotonoha-message-extra-miniplaceholders")
 
    // Optional: compile-time .properties generator
    annotationProcessor("io.github.namiuni:kotonoha-resourcebundle-generator-processor")
}
```
 
### Gradle (Groovy DSL)
 
```groovy
dependencies {
    implementation platform("io.github.namiuni:kotonoha-bom:0.2.0")
 
    implementation "io.github.namiuni:kotonoha-message"
    implementation "io.github.namiuni:kotonoha-translator"
 
    // Optional
    implementation "io.github.namiuni:kotonoha-message-extra-miniplaceholders"
    annotationProcessor "io.github.namiuni:kotonoha-resourcebundle-generator-processor"
}
```
 
### Maven
 
```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.github.namiuni</groupId>
      <artifactId>kotonoha-bom</artifactId>
      <version>0.2.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
 
<dependencies>
  <dependency>
    <groupId>io.github.namiuni</groupId>
    <artifactId>kotonoha-message</artifactId>
  </dependency>
  <dependency>
    <groupId>io.github.namiuni</groupId>
    <artifactId>kotonoha-translator</artifactId>
  </dependency>
 
  <!-- Optional: MiniPlaceholders integration -->
  <dependency>
    <groupId>io.github.namiuni</groupId>
    <artifactId>kotonoha-message-extra-miniplaceholders</artifactId>
  </dependency>
 
  <!-- Optional: compile-time .properties generator -->
  <dependency>
    <groupId>io.github.namiuni</groupId>
    <artifactId>kotonoha-resourcebundle-generator-processor</artifactId>
    <scope>provided</scope>
  </dependency>
</dependencies>
```
 
---
 
## Module Overview
 
| Module | Purpose | Required |
| --- | --- | --- |
| `kotonoha-annotations` | `@Key`, `@Message`, `@Name` etc. | Transitive via other modules |
| `kotonoha-message` | Proxy factory (`KotonohaMessage`) | Yes |
| `kotonoha-translator` | `KotonohaTranslationStore` | Yes |
| `kotonoha-message-extra-miniplaceholders` | MiniPlaceholders integration | No |
| `kotonoha-resourcebundle-generator-processor` | Compile-time `.properties` generation | No |
 
---
 
## Compiler Flag (`-parameters`)
 
If you use `TagNameResolver.annotationOrParameterNameResolver()` to derive tag names from parameter names at runtime, the class must be compiled with the `-parameters` flag.
 
```kotlin
tasks.compileJava {
    options.compilerArgs.add("-parameters")
}
```
 
> [!NOTE]
> If you always annotate parameters explicitly with `@Name`, this flag is not required.
 