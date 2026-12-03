---
hide:
  - navigation
---

# Gradle Shorts

Short answers to common Gradle and Android build-system interview questions. For a more complete explanation, see [Gradle & Build System](../android/gradle-build-system.md).

## Gradle Fundamentals

### What is the difference between Gradle and the Android Gradle Plugin?

Gradle is the general build engine that resolves dependencies, configures projects, and executes tasks. The Android Gradle Plugin, or AGP, adds Android-specific build logic such as manifests, resources, SDK configuration, build variants, signing, lint, DEX conversion, and APK or AAB packaging.

### What are the roles of `settings.gradle.kts`, the root `build.gradle.kts`, and a module's `build.gradle.kts`?

`settings.gradle.kts` defines which modules participate in the build and usually configures plugin and dependency repositories. The root `build.gradle.kts` commonly declares shared plugin versions or minimal root configuration. Each module's `build.gradle.kts` applies plugins, dependencies, and configuration for that module.

### What are the phases of a Gradle build?

The three main phases are initialization, configuration, and execution. Initialization discovers the projects, configuration evaluates build logic and creates the task graph, and execution runs the selected task actions. A configuration-cache hit can reuse the configuration result instead of repeating most of the configuration phase.

### What is a Gradle task?

A task is a unit of build work, such as compiling Kotlin, running tests, generating code, or packaging an APK. A task may be selected directly or as a dependency of another task. Even when it appears in the task graph, Gradle may mark it `UP-TO-DATE`, `FROM-CACHE`, `SKIPPED`, or `NO-SOURCE` instead of running its actions.

### How can you find out why a particular task ran?

Use the original command with `--dry-run` to inspect which tasks were selected. Use `--info` to find why a task was not considered up to date, such as changed inputs, missing outputs, a changed implementation, or missing execution history. A Build Scan can provide a more detailed view of task dependencies, outcomes, and timings.

These answer different questions: `--dry-run` helps investigate why a task was selected for the graph, while `--info` helps investigate why its actions ran instead of being skipped or reused. A dry run does not explain every dependency edge or predict whether a task would be up to date during a real build.

### What is the purpose of the Gradle Wrapper?

The Gradle Wrapper pins the Gradle version used by the project and downloads it when necessary. Developers and CI can run `./gradlew` or `gradlew.bat` without installing Gradle globally, which makes builds more consistent across environments.

## Build Variants and Source Sets

### How do build types, product flavors, and build variants differ?

Build types describe development or distribution modes such as `debug` and `release`. Product flavors describe product editions such as `demo` and `production`. A build variant is a combination of one build type and one flavor from every flavor dimension, for example `demoDebug`.

### How would you create `demoDebug`, `demoRelease`, `productionDebug`, and `productionRelease`?

Define `demo` and `production` product flavors in one flavor dimension and use the standard `debug` and `release` build types. AGP generates the four variants from their combinations. A specific variant can then be built with a task such as `assembleDemoDebug`.

### Which resource wins when it exists in `main`, `demo`, `debug`, and `demoDebug`?

For the `demoDebug` variant, the priority is:

```text
demoDebug > debug > demo > main
```

Therefore, the resource from `src/demoDebug` wins. This overlay behavior applies to resources; duplicate Kotlin or Java classes in active source sets cause a compilation error instead of overriding one another.

### How can you provide variant-specific code or dependencies?

Put code in the corresponding source set, such as `src/demoDebug/kotlin`, and declare dependencies with configurations such as `demoDebugImplementation`. Use `demoImplementation` for every demo variant or `debugImplementation` for every debug variant.

### What can you do when app and library flavors do not match?

Use `matchingFallbacks` when the app and library have the same flavor dimension but use different flavor names. Use `missingDimensionStrategy` when the library has an additional flavor dimension that the app does not define. These APIs solve different kinds of mismatches and are not interchangeable.

### How would you connect a custom task to Android build artifacts using the AGP Variant API?

In `androidComponents.onVariants` (optionally with a selector), register a task per variant. Declare its inputs and outputs; for reading an artifact, set its input from `variant.artifacts.get(SingleArtifact.MERGED_MANIFEST)`, which supplies the artifact lazily and carries its producer dependency. To modify an artifact, connect a `TaskProvider` with `variant.artifacts.use(...).wiredWithFiles(...).toTransform(...)` when that artifact supports transformation. Do not guess AGP task names or paths under `build/intermediates`. Registration alone does not make the task run during `assemble`.

## Dependencies

### How do `api` and `implementation` differ?

`implementation` keeps a dependency internal to the current module and does not expose it on consumers' compile classpaths. `api` exposes the dependency transitively and should be used when its types appear in the module's public API. Prefer `implementation` because it improves encapsulation and can reduce downstream recompilation.

### What are `compileOnly`, `runtimeOnly`, `testImplementation`, and `androidTestImplementation` used for?

`compileOnly` makes a dependency available during compilation but does not package it for runtime. `runtimeOnly` adds a dependency at runtime without putting it on the compilation classpath. `testImplementation` is used by local JVM tests, while `androidTestImplementation` is used by instrumented tests running on an Android device or emulator.

### Where did a transitive dependency come from, and why was its version selected?

Inspect the relevant classpath with:

```bash
./gradlew :app:dependencies --configuration debugRuntimeClasspath
```

Then inspect one dependency with:

```bash
./gradlew :app:dependencyInsight \
  --dependency okhttp \
  --configuration debugRuntimeClasspath
```

`dependencies` shows the dependency tree, while `dependencyInsight` shows incoming paths, conflict resolution, constraints, and why a particular version was selected.

### What problem does `libs.versions.toml` solve?

A version catalog centralizes dependency coordinates, versions, bundles, and aliases, giving modules consistent and type-safe names. It does not enforce architecture boundaries, guarantee the final resolved version, lock dependencies, or verify downloaded artifacts on its own.

## Build Performance and Shared Build Logic

### Why is the first build usually slower than a subsequent build?

The first build may need to download dependencies, start or warm the Gradle daemon, configure the build, and execute tasks without previous outputs or cache entries. Later builds can reuse execution history, unchanged outputs, build-cache entries, and possibly the configuration cache.

### How do up-to-date checks, the build cache, and the configuration cache differ?

Up-to-date checks reuse outputs already present in the current workspace when task inputs and outputs have not changed. The build cache restores task outputs produced by an earlier local or remote build. The configuration cache reuses the result of the configuration phase rather than task outputs.

These mechanisms are not interchangeable: up-to-date checks use the current workspace and execution history, the build cache reuses task outputs, and the configuration cache reuses configuration results.

### Why can a change in one module cause other modules to rebuild?

A change can invalidate downstream tasks when it alters a public ABI, an exposed `api` dependency, resources, generated code, or another declared task input. Broad module dependencies and non-incremental processors can increase the affected area. Use `--info`, Build Analyzer, or a Build Scan to identify which inputs invalidated which tasks.

### How would you identify a build bottleneck?

Measure the same representative build and variant before changing settings. Use Android Studio Build Analyzer, Gradle profiling, task output, or a Build Scan to separate configuration time from task execution and find slow tasks, cache misses, non-incremental processors, or unexpected invalidation.

### Why does expensive work during configuration slow down builds, and how should a custom task declare its inputs and outputs?

Configuration normally happens before task execution and can affect every Gradle invocation, even when the requested task does not need that work. Eager file access, dependency resolution, network calls, or external processes should be avoided during configuration; prefer lazy APIs and model real work as tasks.

Expose every value and file that affects the result through Gradle properties annotated with `@Input`, `@InputFile`/`@InputFiles`, and suitable path sensitivity; declare all generated files with `@OutputFile` or `@OutputDirectory`. This lets Gradle mark a task `UP-TO-DATE` when inputs and outputs have not changed. To reuse results from the build cache, opt a custom task type in with `@CacheableTask` and ensure its outputs are reproducible and relocatable; undeclared inputs or outputs make reuse unreliable.

### When should shared module configuration be moved into a convention plugin?

Use a convention plugin when several modules repeat the same Android, Kotlin, testing, or dependency configuration. Convention plugins provide explicit, type-safe, and testable shared defaults while keeping module scripts small. A one-off setting used by one or two modules usually does not justify a new plugin.
