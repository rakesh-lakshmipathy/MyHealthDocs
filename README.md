# MyHealthDocs

MyHealthDocs is an Android application built with Kotlin and Jetpack Compose.

## Android build concepts

### Plugins and dependencies

A **Gradle plugin** configures or extends the build system. It can teach Gradle how to compile an Android module, package and sign an application, generate code, or run additional checks.

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
}
```

A **dependency** supplies code or build-time tooling. Dependencies can serve different purposes:

- `implementation(...)` adds a library whose APIs are available to application code.
- `ksp(...)` adds a build-time symbol processor that generates code; it is not packaged as an API that the application calls.
- `testImplementation(...)` adds a library used only by local tests.
- `androidTestImplementation(...)` adds a library used by instrumented Android tests.

```kotlin
dependencies {
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
}
```

In short, a plugin configures **how the project is built**, while a dependency provides **code or tooling used by the application or build**.

### Kotlin Symbol Processing (KSP)

KSP stands for **Kotlin Symbol Processing**. During a build, it allows processors to inspect Kotlin declarations and generate additional source code from annotations and type information.

KSP has three relevant parts:

1. The KSP Gradle plugin enables symbol processing in a module.
2. A processor such as the Hilt or Room compiler understands a library's annotations.
3. Generated Kotlin or Java code is compiled together with handwritten source code.

```kotlin
plugins {
    alias(libs.plugins.ksp)
}

dependencies {
    ksp(libs.hilt.compiler)
}
```

The plugin and processor are both necessary: the plugin provides the processing system, while the processor provides the library-specific generator.

#### Who generates and includes the code?

Usually, the **processor dependency generates the actual code**. The KSP plugin provides the machinery that discovers and runs the processor and connects its output to Kotlin compilation.

```text
KSP Gradle plugin
-> creates and schedules symbol-processing tasks
-> loads processor dependencies
-> connects generated output to compilation

Processor dependency (for example, hilt-compiler)
-> recognizes library-specific annotations
-> decides what code must be generated
-> writes generated files through KSP
```

For example:

```kotlin
plugins {
    alias(libs.plugins.ksp)
}

dependencies {
    ksp(libs.hilt.compiler)
}
```

Here, KSP operates the code-generation system, while `hilt-compiler` contains the Hilt-specific generation logic.

It is reasonable to say that the KSP plugin helps include generated code in the build, but this is not the general definition of a plugin. A broader and more accurate definition is:

> A plugin adds or changes Gradle's build behavior.

Different plugins add different kinds of build behavior:

```text
Android application plugin
-> compiles, packages, and signs the application

Kotlin Android plugin
-> compiles Kotlin source code for Android

KSP plugin
-> runs symbol processors and connects generated code to compilation

Hilt plugin
-> integrates generated Hilt base classes using bytecode transformation

Google Services plugin
-> reads google-services.json and generates Android resources

Kotlin serialization plugin
-> adds serialization support to Kotlin compilation
```

Therefore, including generated code is one possible responsibility of a plugin, not the purpose of every plugin.

Generated KSP output normally appears under:

```text
app/build/generated/ksp/debug/
app/build/generated/ksp/release/
```

Files inside `build/` are generated artifacts and should not be edited manually.

### Hilt and code generation

Hilt uses code generation to construct and connect the application's dependency graph.

```text
Hilt Gradle plugin  -> integrates Hilt with the Android build
KSP Gradle plugin   -> enables Kotlin symbol processing
hilt-android        -> provides annotations and runtime APIs
hilt-compiler       -> generates Hilt implementation code
```

The Hilt Gradle plugin also performs a bytecode transformation. This allows application code to extend normal Android base classes:

```kotlin
@HiltAndroidApp
class MyHealthDocsApplication : Application()
```

Without that transformation, application code would need to reference a generated Hilt base class directly, which is less convenient and provides a poorer IDE experience.

### Room and code generation

Room also needs a compiler to generate database implementations for annotated entities, DAOs, and database classes.

```kotlin
dependencies {
    implementation(libs.androidx.room.runtime)
    implementation(libs.androidx.room.ktx)
    ksp(libs.androidx.room.compiler)
}
```

For both Room and Hilt, one KSP plugin can run multiple processors. The plugin is applied once to the module, and each processor is added with its own `ksp(...)` dependency.

## Version catalog

This project uses `gradle/libs.versions.toml` as a Gradle version catalog. It centralizes versions, libraries, and plugin declarations so build files can use type-safe aliases.

```toml
[versions]
ksp = "KSP_VERSION"
hilt = "HILT_VERSION"

[libraries]
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hilt" }
hilt-compiler = { module = "com.google.dagger:hilt-compiler", version.ref = "hilt" }

[plugins]
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
```

These entries become aliases in Kotlin build scripts:

```kotlin
plugins {
    alias(libs.plugins.ksp)
    alias(libs.plugins.hilt)
}

dependencies {
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
}
```

The root `build.gradle.kts` commonly declares shared plugins with `apply false`:

```kotlin
plugins {
    alias(libs.plugins.ksp) apply false
    alias(libs.plugins.hilt) apply false
}
```

This makes the plugins available to subprojects without applying them to the root project. The `app` module then applies the plugins it actually needs.

> The placeholder values `KSP_VERSION` and `HILT_VERSION` are explanatory examples. Replace them with compatible versions before adding this configuration to the build.
