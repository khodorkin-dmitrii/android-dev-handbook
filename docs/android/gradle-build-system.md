# Gradle & Build System

Gradle is the build tool used by Android projects. It resolves dependencies, configures modules, selects and executes tasks, and produces test or distribution artifacts. The Android Gradle Plugin (AGP) adds Android-specific concepts such as manifests, resources, SDK levels, build variants, signing, lint, and APK/AAB packaging.

**Compact reference:** [Gradle Shorts](../shorts/gradle.md)

## Gradle, AGP, and the build lifecycle

Gradle is the general build engine; AGP is a plugin that teaches it how to build Android applications and libraries. Kotlin, KSP, serialization, and other plugins add their own tasks and configuration.

A Gradle invocation has three main phases:

1. **Initialization** - reads the settings file and determines which projects participate in the build.
2. **Configuration** - evaluates build logic, applies plugins, and creates/configures the task graph.
3. **Execution** - runs the selected tasks and their dependencies.

Code that configures a task runs when Gradle configures that task; a task action such as `doLast {}` or `@TaskAction` runs during execution if the task actually runs. With lazy task registration, an unrelated task may never be configured. A configuration-cache hit can also reuse the task graph without rerunning the configuration phase.

This distinction matters for performance. Expensive work during configuration slows any invocation that configures it, even when the requested task does not need that work. A configuration-cache hit can skip the phase, but changed configuration inputs cause it to run again. Defer work with lazy APIs and model build operations as tasks with declared inputs and outputs.

## Tasks and execution diagnostics

A **task** is a unit of build work, such as compiling Kotlin, running tests, or packaging an APK. Gradle selects the requested task and its prerequisites (for example, dependencies declared with `dependsOn` or inferred from task outputs consumed by another task). A task can be part of the execution graph without running its actions: Gradle may mark it `UP-TO-DATE`, `FROM-CACHE`, `SKIPPED`, or `NO-SOURCE`.

To investigate a task, answer two separate questions:

1. **Why was it selected?** Run the original command with `--dry-run`, for example `./gradlew :app:assembleDebug --dry-run`, to see the task graph without running task actions. Then inspect the requested task's dependency chain and relevant plugin or build-script configuration. The graph shows *what* was selected; it does not explain every dependency edge automatically.
2. **Why did its actions run again?** Run the original command with `--info` and find the task's up-to-date or execution reason. Check changed inputs or outputs, missing outputs, a changed task implementation, absent previous execution history, disabled up-to-date checks, or `--rerun-tasks`. A Build Scan (`--scan`) can help compare task outcomes and timings; check what it captures before publishing one.

Use the same command and build variant that triggered the unexpected task. `--dry-run` cannot tell you whether its actions would have been up to date in a real build.

### Custom task inputs, outputs, and caching

Declare every value that affects the result as a task input (`Property<T>` with `@Input`); use `@InputFile` or `@InputFiles` and appropriate `@PathSensitive` normalization for file inputs. Declare generated files or directories with `@OutputFile` or `@OutputDirectory`. For example, in `build.gradle.kts`:

```kotlin
import org.gradle.api.DefaultTask
import org.gradle.api.file.RegularFileProperty
import org.gradle.api.provider.Property
import org.gradle.api.tasks.CacheableTask
import org.gradle.api.tasks.Input
import org.gradle.api.tasks.OutputFile
import org.gradle.api.tasks.TaskAction

@CacheableTask
abstract class GenerateLabel : DefaultTask() {
    @get:Input abstract val label: Property<String>
    @get:OutputFile abstract val outputFile: RegularFileProperty

    @TaskAction
    fun generate() {
        val file = outputFile.get().asFile
        file.parentFile.mkdirs()
        file.writeText(label.get())
    }
}

tasks.register<GenerateLabel>("generateLabel") {
    label.set("demo")
    outputFile.set(layout.buildDirectory.file("generated/label.txt"))
}
```

When inputs and outputs are unchanged in the current workspace, Gradle can skip the task as `UP-TO-DATE`. With the build cache enabled, a cache hit can restore its output as `FROM-CACHE`. Custom task types are not cacheable by default: `@CacheableTask` opts this type in, but only use it when all relevant inputs and outputs are declared and the output is reproducible and relocatable. Avoid hidden inputs such as the current time or undeclared environment variables.

## Project structure and repositories

A typical Kotlin DSL project contains:

- `settings.gradle.kts` - names the build, includes modules, and usually configures plugin and dependency repositories;
- root `build.gradle.kts` - declares shared plugin versions or minimal root-level configuration;
- module `build.gradle.kts` - applies plugins and configures one application, library, or feature module;
- `gradle/libs.versions.toml` - optional version catalog for dependency and plugin aliases;
- `gradle.properties` - project-wide Gradle properties;
- `gradle/wrapper` plus `gradlew` / `gradlew.bat` - pins and launches the project's Gradle version.

Plugin repositories and library repositories serve different purposes:

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}

include(":app", ":feature:profile", ":core:network")
```

Keep repository declarations centralized when possible. Adding arbitrary repositories inside modules makes dependency resolution harder to audit and reproduce.

## Modules and shared build logic

Each module applies plugins that define its role, for example `com.android.application` or `com.android.library`. Dependencies should follow clear directions: features may depend on stable core APIs, while the application module acts as the final composition root. Cycles usually indicate misplaced responsibilities or missing contracts.

If many modules repeat the same Android and Kotlin setup, extract it into convention plugins, commonly in an included build such as `build-logic`. Convention plugins provide type-safe, testable shared defaults while keeping module scripts small. Avoid a large `subprojects {}` block that invisibly mutates every module.

Modularization does not automatically improve build speed. It helps only when boundaries enable parallel work and prevent broad recompilation; excessive modules and dependencies add configuration and maintenance cost.

## Android Gradle Plugin configuration

AGP exposes the `android` DSL:

```kotlin
android {
    namespace = "com.example.app"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.example.app"
        minSdk = 26
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"
    }
}
```

- `compileSdk` controls which Android APIs are available at compile time.
- `minSdk` is the lowest API level on which the app can be installed.
- `targetSdk` declares the Android behavior level against which the app was tested and may enable newer platform behavior changes.
- `namespace` is used for generated classes such as `R`; an app's `applicationId` identifies the installed and published application.

AGP also performs manifest merging, resource processing, code generation, DEX conversion, signing, lint integration, shrinking, and packaging. Gradle, AGP, the JDK, Kotlin, and Android Studio have compatibility constraints, so upgrades should be performed together with their official compatibility guidance.

## Dependency configurations

Dependencies belong in the module that uses them:

```kotlin
dependencies {
    implementation(libs.okhttp)
    testImplementation(libs.junit)
    androidTestImplementation(libs.androidx.junit)
    ksp(libs.room.compiler)
}
```

Common configurations include:

- `implementation` - available to the module but not exposed on consumers' compile classpaths;
- `api` - exposed to consumers because dependency types form part of the module's public API;
- `compileOnly` - needed to compile but absent from the runtime package;
- `runtimeOnly` - needed at runtime but not for compilation;
- `testImplementation` and `androidTestImplementation` - local and instrumented test dependencies;
- `ksp` or `kapt` - dependencies used by the corresponding code-generation tool.

Prefer `implementation`. Use `api` when a public signature genuinely exposes a dependency type. Overusing `api` weakens encapsulation and can cause changes to invalidate more downstream compilation.

KSP understands Kotlin symbols directly and is generally preferable when a library supports it. Migration still requires validation: not every annotation processor has a KSP implementation, and generated behavior can differ.

### Version catalogs

A version catalog centralizes aliases and coordinates:

```toml
[versions]
retrofit = "2.11.0"

[libraries]
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }
```

```kotlin
dependencies {
    implementation(libs.retrofit)
}
```

Catalogs make names consistent, but they do not enforce dependency boundaries or guarantee that all libraries use one version. Use dependency locking or verification when stronger reproducibility or supply-chain protection is required.

## Build types, flavors, variants, and source sets

Build types usually describe development stages such as `debug` and `release`. Product flavors describe product editions such as brand, environment, or distribution channel. AGP creates a variant from their combination.

```kotlin
// app/build.gradle.kts (com.android.application)
android {
    flavorDimensions += "edition"
    productFlavors {
        create("demo") {
            dimension = "edition"
            applicationIdSuffix = ".demo"
        }
        create("production") { dimension = "edition" }
    }
    buildTypes {
        getByName("debug") { applicationIdSuffix = ".debug" }
        getByName("release") { isMinifyEnabled = true }
    }
}
```

This creates `demoDebug`, `demoRelease`, `productionDebug`, and `productionRelease`. Build one APK with, for example, `./gradlew :app:assembleDemoDebug` or `./gradlew :app:assembleProductionRelease`. The suffixes give the editions and debug builds distinct application IDs so they can coexist on a device; release signing still needs to be configured for distribution.

Source sets provide code and resources for a scope: `src/main`, `src/debug`, `src/release`, `src/test`, `src/androidTest`, or a flavor/variant-specific directory. For the same resource in `demoDebug`, the merge priority is `src/demoDebug` > `src/debug` > `src/demo` > `src/main`, so the `demoDebug` resource wins when all four define it. This overlay rule applies to resources; duplicate Kotlin or Java classes in active source sets cause a build error instead of overriding one another. More flavors multiply variants, tasks, CI work, and places where behavior can hide. Prefer runtime configuration when separate build artifacts are not actually required, and never place secrets in `BuildConfig` or resources: packaged values can be extracted.

### Variant-specific code and dependencies

Keep a shared interface in `src/main/kotlin`. Put an implementation needed only by `demoDebug` in `src/demoDebug/kotlin`; use `src/debug/kotlin` when it should serve every debug flavor. Each built variant must contain the implementation it uses. Do not also define the same class in `main`: active source sets are compiled together, so duplicate classes fail the build.

For a dependency used only by `demoDebug`, declare its variant configuration in the app module's `build.gradle.kts`:

```kotlin
val demoDebugImplementation by configurations.creating

dependencies {
    demoDebugImplementation(project(":demo-support"))
}
```

Use `demoImplementation` for every demo build or `debugImplementation` for every debug build. A dependency's own Android variant is matched separately when it is resolved.

### Matching app and library flavors

AGP matches an app variant to a compatible variant of each Android library dependency. If both modules have an `edition` dimension but the library has `trial` instead of the app's `demo` flavor, declare an ordered fallback on the consuming app flavor:

```kotlin
// app/build.gradle.kts; the library has an "edition" flavor named "trial"
android {
    productFlavors {
        getByName("demo") {
            matchingFallbacks += listOf("trial")
        }
    }
}
```

AGP uses the first available fallback in that dimension. Choose only a library flavor whose behavior is compatible with the app. If the library has an *extra flavor dimension* absent from the app, use `missingDimensionStrategy("dimension", "preferredFlavor")` in the app's `defaultConfig` (or a specific flavor) instead. A dimension present only in the app does not need this strategy.

### Connecting custom tasks to AGP build artifacts

Use the AGP Variant API when a task needs an Android build artifact. In `androidComponents.onVariants`, optionally select variants, register a task lazily, and set its declared input from `variant.artifacts.get(...)`. For example, a task that reads the final merged manifest of each release variant can be wired in `app/build.gradle.kts`:

```kotlin
import com.android.build.api.artifact.SingleArtifact
import org.gradle.api.DefaultTask
import org.gradle.api.file.RegularFileProperty
import org.gradle.api.tasks.InputFile
import org.gradle.api.tasks.OutputFile
import org.gradle.api.tasks.PathSensitive
import org.gradle.api.tasks.PathSensitivity
import org.gradle.api.tasks.TaskAction

abstract class InspectMergedManifest : DefaultTask() {
    @get:InputFile
    @get:PathSensitive(PathSensitivity.NONE)
    abstract val manifestFile: RegularFileProperty

    @get:OutputFile
    abstract val reportFile: RegularFileProperty

    @TaskAction
    fun inspect() {
        val lines = manifestFile.get().asFile.readText().lineSequence().count()
        val report = reportFile.get().asFile
        report.parentFile.mkdirs()
        report.writeText("Merged manifest lines: $lines\n")
    }
}

androidComponents {
    onVariants(selector().withBuildType("release")) { variant ->
        tasks.register<InspectMergedManifest>("inspect${variant.name.replaceFirstChar { it.uppercase() }}Manifest") {
            manifestFile.set(variant.artifacts.get(SingleArtifact.MERGED_MANIFEST))
            reportFile.set(layout.buildDirectory.file("reports/manifests/${variant.name}.txt"))
        }
    }
}
```

The artifact provider carries the producing task dependency, so the manifest is ready when this inspection task is requested. Registering the task does **not** automatically add it to `assemble`: wire its provider to a consumer or lifecycle task if it must run as part of another workflow. If the task must **change** an AGP artifact, use `variant.artifacts.use(taskProvider).wiredWithFiles(input, output).toTransform(SingleArtifact.MERGED_MANIFEST)` for a transformable file artifact instead. Choose the operation and `wiredWith*` method according to the artifact's supported operations, cardinality, and file or directory type. Avoid hard-coded `build/intermediates` paths, AGP task names, eager `get()` calls during configuration, and `afterEvaluate` hooks.

## APK, AAB, and shrinking

An APK is an installable package containing DEX code, resources, the manifest, and optional native libraries. It is convenient for local installation, testing, and distribution outside stores.

An Android App Bundle (AAB) is a publishing artifact, not something installed directly with `adb install`. Google Play turns it into device-specific APKs, potentially splitting by ABI, screen density, language, or dynamic feature. Use `bundletool` when you need to inspect or test APKs generated from a bundle.

AAB delivery can reduce download size, but it does not remove the need to optimize the application. Release builds should normally use R8 and resource shrinking, supported by tested keep rules. Also remove unused dependencies and assets, limit packaged ABIs and languages when appropriate, and introduce dynamic features only when their delivery benefit justifies the complexity.

## Wrapper and reproducible builds

Developers and CI should run the checked-in Gradle Wrapper:

```shell
./gradlew assembleDebug
./gradlew test
```

The wrapper downloads the version declared in `gradle-wrapper.properties`, so a global Gradle installation is unnecessary. Commit the wrapper files, upgrade them deliberately, and verify the distribution checksum. Reproducibility also depends on pinned dependencies, controlled repositories, matching JDK/toolchain versions, and avoiding environment-dependent build logic.

## Build performance and diagnosis

Optimize measured bottlenecks rather than relying on folklore. Build scans, Gradle profiling, task output, and Android Studio Build Analyzer can reveal slow configuration, non-incremental processors, cache misses, and unexpectedly invalidated tasks.

Useful principles:

- declare task inputs and outputs for up-to-date checks; opt custom task types into build-cache reuse only when their outputs are reproducible and relocatable;
- use the build cache to reuse task outputs and the configuration cache to reuse configuration results - they solve different problems;
- avoid unnecessary `clean` builds, dynamic dependency versions, and changing generated files;
- prefer lazy Gradle APIs and do no expensive work while configuring the build;
- reduce broad module dependencies and migrate from KAPT to KSP where supported;
- confirm improvements with representative local and CI builds.

## Common pitfalls

- confusing Gradle with AGP or treating Android Studio as the build system;
- incompatible Gradle, AGP, JDK, or Kotlin versions;
- exposing internal dependencies through `api`;
- cyclic or overly broad module dependencies;
- duplicated or hidden cross-module configuration;
- excessive flavors and variant-specific behavior;
- secrets embedded in build files or packaged constants;
- custom tasks without declared inputs and outputs;
- running network, process, or file-generation work during configuration;
- assuming a cache, KSP migration, or modularization is faster without measuring.

**Key idea:** a healthy Android build is explicit, reproducible, and unsurprising. Its module graph, inputs, outputs, and variant differences should be easy to explain.

## Related topics { data-search-exclude }

- [Multi-module Architecture](../architecture/multi-module.md)
- [Performance & Memory](performance-memory.md)
- [Testing Strategy](../testing/strategy.md)

