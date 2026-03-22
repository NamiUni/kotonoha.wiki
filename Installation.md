## Requirements
 
- Java 21+
- Adventure 4.26.1+
 
## Dependencies
 
Pick the modules you need. The BOM manages versions consistently.
 
### Gradle (Kotlin DSL)
 
```kotlin
dependencies {
    implementation(platform("io.github.namiuni:kotonoha-bom:0.2.0"))
 
    // Proxy usage
    implementation("io.github.namiuni:kotonoha-message")
 
    // Interface-based translation registration
    implementation("io.github.namiuni:kotonoha-translator")
 
    // Optional: MiniPlaceholders integration
    implementation("io.github.namiuni:kotonoha-message-extra-miniplaceholders")
 
    // Optional: compile-time .properties generation
    annotationProcessor("io.github.namiuni:kotonoha-resourcebundle-generator-processor")
}
```
 
### Gradle (Groovy DSL)
 
```groovy
dependencies {
    implementation platform("io.github.namiuni:kotonoha-bom:0.2.0")
 
    implementation "io.github.namiuni:kotonoha-message"
    implementation "io.github.namiuni:kotonoha-translator"
 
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
 
  <!-- Optional -->
  <dependency>
    <groupId>io.github.namiuni</groupId>
    <artifactId>kotonoha-message-extra-miniplaceholders</artifactId>
  </dependency>
  <dependency>
    <groupId>io.github.namiuni</groupId>
    <artifactId>kotonoha-resourcebundle-generator-processor</artifactId>
    <scope>provided</scope>
  </dependency>
</dependencies>
```
 
## Compiler Flag (`-parameters`)
 
If you use `TagNameResolver.annotationOrParameterNameResolver()` to infer tag names from parameter names, compile with `-parameters`.
 
```kotlin
tasks.compileJava {
    options.compilerArgs.add("-parameters")
}
```
 
> [!NOTE]
> If you always annotate parameters explicitly with `@Name`, this flag is not required.
 