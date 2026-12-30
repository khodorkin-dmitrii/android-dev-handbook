# Coroutine Scopes & Cancellation

Coroutine scope defines the lifetime of asynchronous work. Cancellation stops that work when its owner is gone, or when a newer operation replaces it.

In Android, the key question is not just “how do I launch a coroutine?”, but “who owns this work, and when should it stop?”

## Choose scope by owner

A coroutine should run in a scope that matches the lifetime of the work:

- `viewModelScope` - screen state and user actions owned by a `ViewModel`;
- `lifecycleScope` - work owned by an `Activity` or `Fragment`;
- `repeatOnLifecycle` / lifecycle-aware collection - UI collection that should start and stop with lifecycle state;
- `coroutineScope` / `supervisorScope` - child work owned by the current suspend operation; both wait for their block and children;
- an explicitly managed application/external scope - work owned by a longer-lived component;
- `WorkManager` - persistent, deferrable work that needs scheduling beyond the current process lifetime.

Avoid choosing a scope just because it is easy to access. The owner determines the lifetime.

```kotlin
class ProfileViewModel(
    private val repository: ProfileRepository,
) : ViewModel() {

    private val _uiState = MutableStateFlow(ProfileUiState())
    val uiState: StateFlow<ProfileUiState> = _uiState.asStateFlow()

    fun loadProfile(userId: String) {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true) }

            try {
                val profile = repository.loadProfile(userId)
                _uiState.update {
                    it.copy(isLoading = false, profile = profile)
                }
            } catch (e: IOException) {
                _uiState.update {
                    it.copy(isLoading = false, error = UiError.Network)
                }
            }
        }
    }
}
```

Here the work belongs to the `ViewModel`. When the `ViewModel` is cleared, the running coroutine is cancelled.

## Structured concurrency

Structured concurrency ties child coroutines to their parent operation. The parent waits for its structured children before completing, cancellation propagates downward, and failure propagation follows the job hierarchy.

This prevents asynchronous work from leaking outside its owner. If a screen, request, or use case is finished, related child work should also finish or be cancelled.

```kotlin
suspend fun loadDashboard(): Dashboard = coroutineScope {
    val user = async { api.getUser() }
    val cards = async { api.getCards() }

    Dashboard(
        user = user.await(),
        cards = cards.await(),
    )
}
```

With `coroutineScope`, if one child fails with an exception other than `CancellationException`, sibling coroutines are cancelled and the error is propagated upward. This is usually correct for all-or-nothing work.

`GlobalScope` is usually a smell in Android code because the coroutine has no clear owner. It is harder to cancel, test, and reason about.

## `Job` and cancellation hierarchy

A `Job` represents cancellable coroutine work. A scope contains a `Job`, and child coroutines form a hierarchy under it.

When a parent `Job` is cancelled, its children are cancelled too.

```kotlin
val job = viewModelScope.launch {
    repository.sync()
}

job.cancel()
```

Manual `Job` tracking is useful when a new user action replaces an old operation:

```kotlin
private var searchJob: Job? = null

fun onQueryChanged(query: String) {
    searchJob?.cancel()

    searchJob = viewModelScope.launch {
        val result = repository.search(query)
        _uiState.update { it.copy(result = result) }
    }
}
```

For Flow-based search, `flatMapLatest` often expresses the same replacement behavior more cleanly.

### Passing `Job` to `launch`

Context elements have unique keys. In `scope.launch(Job())`, the supplied `Job` replaces the inherited parent `Job`; the builder then creates its own coroutine `Job` as a child of that supplied job. A new `Job()` or `SupervisorJob()` without a parent is independent of the original scope.

```text
scope Job                         independent Job() / SupervisorJob()
  (no link to the new launch)        +-- launch Job (ordinary)
                                          +-- child A
                                          +-- child B
```

This is incorrect when the work should stop with the screen:

```kotlin
val detachedParent = Job()
val task = viewModelScope.launch(detachedParent) {
    repository.refresh()
}
// Clearing the ViewModel does not cancel task through its Job hierarchy.
// Whoever creates detachedParent must manage its lifetime.
task.cancel()
detachedParent.cancel()
```

Keep the inherited parent for screen-owned work:

```kotlin
val task = viewModelScope.launch {
    repository.refresh()
}
// Clearing the ViewModel cancels task and its structured children.
```

Explicit jobs do not inevitably cause memory leaks. The risk is work continuing beyond its intended lifetime, retaining resources or references to a screen. Finite work may finish normally. `Job(parentJob)` preserves downward cancellation from that parent, but adds a manually managed job that does not complete automatically when its children finish; its owner must complete or cancel it. Prefer the inherited job for ordinary child work. See the [Job contract](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-job/).

`launch(SupervisorJob())` also creates an ordinary `launch` job. A failure in child A cancels that launch and child B. Only the supervisor's **immediate** children are isolated; the grandchildren in this diagram are not. The independent supervisor survives the launch failure and needs explicit cleanup. The [builder implementation](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-core/common/src/Builders.common.kt) shows the additional coroutine job.

## `coroutineScope` vs `supervisorScope`

Use `coroutineScope` when child tasks belong to one all-or-nothing operation. A non-cancellation failure of one child cancels the others.

Use `supervisorScope` when child tasks are independent and partial success is valid.

```kotlin
suspend fun loadBlocks(): Blocks = supervisorScope {
    val news = async { api.getNews() }
    val banners = async { api.getBanners() }

    Blocks(
        news = try { news.await() } catch (e: IOException) { emptyList() },
        banners = try { banners.await() } catch (e: IOException) { emptyList() },
    )
}
```

Here the caller owns the operation and waits for both requests. Only the expected `IOException` becomes a fallback; cancellation propagates. A bare `runCatching` also catches `CancellationException`, so it must not silently convert cancellation into success.

Supervision isolates failure propagation, rather than consuming exceptions. A failure other than `CancellationException` in one immediate child does not cancel the supervisor or its other children. Ordinary child cancellation does not fail the parent even with a regular `Job`. Cancellation of a parent still cancels its descendants. See the [SupervisorJob contract](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-core/common/src/Supervisor.kt).

Android `viewModelScope` uses supervision by default. Its direct children are isolated from each other's failures, but unhandled exceptions still require an error policy and can crash the application.

### Why `withContext(SupervisorJob())` is different

`withContext` creates a scoped coroutine with ordinary child-failure semantics. Replacing its parent job does not turn that coroutine into a supervisor:

```text
withContext(SupervisorJob()):
caller Job                        independent SupervisorJob()
  (waits for the call)               +-- withContext Job (ordinary scoped coroutine)
                                          +-- child A
                                          +-- child B

supervisorScope:
caller Job
  +-- supervisorScope Job (supervisor, scoped coroutine)
        +-- child A
        +-- child B
```

In the first case, child A's failure cancels the `withContext` coroutine and child B. The call waits for cleanup, then throws the failure to the caller; the independent supervisor does not handle it. Cancellation of the caller does not reach this block through the job hierarchy. Dispatcher changes can additionally cause cancellation when returning to the caller. Replacing the job is not a supported pattern for new code; see [withContext](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/with-context.html).

Use a structured supervision boundary instead:

```kotlin
// Incorrect isolation: withContext(SupervisorJob()) { ... }
suspend fun refreshIndependentBlocks() = supervisorScope {
    launch {
        try {
            refreshNews()
        } catch (e: IOException) {
            showNewsError(e)
        }
    }
    launch { refreshBanners() }
}
```

The caller owns this operation. The first child handles its expected I/O failure, and the second keeps running. Unexpected `launch` exceptions need their own handling policy. Cancellation of the caller cancels the supervisor and both children. An exception thrown by the `supervisorScope` block itself cancels its children and is rethrown to the caller. For example, an uncaught exception from `await()` inside the block has this effect. Both scoped functions wait for children, including cancellation cleanup, before returning. See [supervisorScope](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/supervisor-scope.html).

### `launch`, `async` and exception ownership

- `launch` has no result carrying its exception. With an ordinary parent, failure propagates upward. For a root coroutine or a direct supervised child, an unhandled exception reaches `CoroutineExceptionHandler` or the platform's unhandled-exception mechanism. `join()` only waits; it does not rethrow the target's failure.
- `async` stores its failure in `Deferred`; `await()` rethrows it. With an ordinary parent, failure also cancels that parent immediately, even before `await()`. Catching only around `await()` does not undo that cancellation. With a supervising parent, catch expected failures at `await()` or inside the child.
- `CoroutineExceptionHandler` observes otherwise unhandled failures of completed coroutines. It cannot resume the failed coroutine or restore cancelled siblings. It does not replace `try/catch`, does not handle `async` results, and a handler on an ordinary child does not stop propagation to its parent.

Handle recoverable errors inside the work, or around the scoped suspend call. Install a handler at the relevant root/supervised `launch` boundary for final reporting. Normal `CancellationException` is not reported as an unhandled failure. See [exception handling](https://kotlinlang.org/docs/exception-handling.html) and the [handler contract](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-exception-handler/).

### Work that outlives the current call

Choose an explicit owner instead of adding `Job()` to a builder. For example, inject a scope managed by an application component or session owner:

```kotlin
class RefreshOwner(
    dispatcher: CoroutineDispatcher,
    reportFailure: (Throwable) -> Unit,
) : AutoCloseable {
    private val job = SupervisorJob()
    private val handler = CoroutineExceptionHandler { _, error -> reportFailure(error) }
    val scope = CoroutineScope(job + dispatcher + handler)

    override fun close() { job.cancel() }
}

fun scheduleRefresh(externalScope: CoroutineScope): Job =
    externalScope.launch { refreshCache() }
```

The component retains `RefreshOwner`, calls `close()` when its lifetime ends, and supplies the error-reporting policy. The returned job allows an individual cancellation or `join()`. The current caller does not own this task; cancellation of that caller does not cancel the external task. Use `coroutineScope` / `supervisorScope` instead when the operation must own and await its children. An application scope lives only in the current process and cannot guarantee completion after process death; use [WorkManager](../android/background-work-system-behavior.md) for persistent scheduling. `GlobalScope` is not the standard fix. See [Android coroutine best practices](https://developer.android.com/kotlin/coroutines/coroutines-best-practices).

## `viewModelScope`

`viewModelScope` is tied to a `ViewModel` and is cancelled when `onCleared()` is called.

Use it for screen-level asynchronous work:

- loading screen data;
- handling user actions;
- updating `StateFlow` and `SharedFlow`;
- calling repositories or use cases;
- coordinating UI state.

`viewModelScope` does not survive process death and is not a tool for guaranteed background execution. Use `WorkManager` for reliable deferrable work that must continue outside the UI lifetime.

`viewModelScope` uses the main dispatcher by default. Heavy CPU or I/O work should switch dispatcher inside the appropriate repository or use case:

```kotlin
suspend fun parseLargeFile(file: File): ParsedData =
    withContext(Dispatchers.Default) {
        parser.parse(file)
    }
```

## Cooperative cancellation

Coroutine cancellation is cooperative. A coroutine is not killed immediately at an arbitrary instruction. It must reach a cancellable suspension point or check cancellation explicitly.

Common cancellable points include:

- `delay()`;
- `withContext()`;
- Flow collection and operators;
- many network/database calls when the library supports cancellation;
- `withTimeout()`.

CPU-heavy loops should check cancellation manually:

```kotlin
suspend fun calculate(items: List<Item>): Result =
    withContext(Dispatchers.Default) {
        val builder = ResultBuilder()

        for (item in items) {
            ensureActive()
            builder.add(process(item))
        }

        builder.build()
    }
```

Typical mistakes:

- using `GlobalScope` for regular app work;
- catching `Exception` and swallowing `CancellationException`;
- running a long CPU loop without `ensureActive()` or suspension points;
- not cancelling old work when a newer user action replaces it;
- showing cancellation as a user-visible error.

## `CancellationException`

`CancellationException` is the normal control signal for coroutine cancellation. Do not treat it as a regular failure.

If you catch `Exception`, rethrow `CancellationException` first:

```kotlin
try {
    repository.load()
} catch (e: CancellationException) {
    throw e
} catch (e: IOException) {
    showNetworkError()
} catch (e: Exception) {
    showUnexpectedError()
}
```

The same rule applies to Flow:

```kotlin
flow
    .catch { e ->
        if (e is CancellationException) throw e
        emit(UiState.Error)
    }
    .collect { state ->
        render(state)
    }
```

Swallowing cancellation can break structured concurrency and keep work alive longer than expected.

## Cleanup and timeout

Use `try/finally` when resources must be closed or temporary UI state must be reset after cancellation.

```kotlin
viewModelScope.launch {
    _uiState.update { it.copy(isLoading = true) }

    try {
        repository.refresh()
    } finally {
        _uiState.update { it.copy(isLoading = false) }
    }
}
```

If cleanup itself must call a suspend function after cancellation, wrap only that small cleanup part with `NonCancellable`:

```kotlin
try {
    uploadFile()
} finally {
    withContext(NonCancellable) {
        repository.markUploadFinished()
    }
}
```

Use `NonCancellable` carefully. It delays cancellation and should not keep ordinary business work alive after the owner was cancelled.

Use `withTimeout()` or `withTimeoutOrNull()` to limit execution time:

```kotlin
val config = withTimeoutOrNull(10_000) {
    repository.fetchRemoteConfig()
}
```

`withTimeout()` throws `TimeoutCancellationException`, a subtype of `CancellationException`. Timeout should be combined with clear error mapping and a careful retry policy. Do not blindly retry validation errors, payments, or operations that may create duplicate effects.

Verify both success before the deadline and cancellation after it: wait for `finally` cleanup and check that no late result is published. On a test dispatcher, this operation deadline uses virtual time; the separate `runTest` timeout guards real test duration. See [timeout and cancellation tests](../testing/coroutines-flow-testing.md#timeout-cancellation).

## Practical Android rules

- Choose the scope by the lifetime of the work owner.
- Use `viewModelScope` for `ViewModel`-owned screen work.
- Use lifecycle-aware APIs for UI collection.
- Use `WorkManager` for reliable deferrable background work.
- Use `coroutineScope` for all-or-nothing parallel work.
- Use `supervisorScope` for independent child tasks with partial success.
- Avoid `GlobalScope` in regular app code.
- Rethrow `CancellationException`.
- Add cancellation checks to CPU-heavy loops.
- Keep cleanup small and explicit.

## Related topics { data-search-exclude }

- [Coroutines Basics](basics.md)
- [Flow Basics](flow-basics.md)
- [Channels](channels.md)
- [Lifecycle-aware Collection](lifecycle-aware-collection.md)
- [Coroutines & Flow Testing](../testing/coroutines-flow-testing.md)
- [UI State Architecture](../architecture/ui-state.md)
