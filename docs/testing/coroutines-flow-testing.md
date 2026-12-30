# Coroutines & Flow Testing

Coroutine tests should control execution order, virtual time and completion. Flow tests additionally need an explicit collection strategy because a stream may be cold, hot, finite or never-ending.

Merely wrapping code in `runTest` does not test timing. Arrange a controllable source, advance to meaningful boundaries, and assert intermediate state, cancellation and cleanup.

## Testing coroutines

### Dependencies and API version

This documentation repository has no Kotlin build or pinned coroutine dependency. The examples below use kotlinx.coroutines **1.10.2** semantics and JUnit 4. Keep core and test versions aligned in the consuming JVM test module:

```kotlin
dependencies {
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2")
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.10.2")
    testImplementation("junit:junit:4.13.2")
}
```

The snippets omit routine imports: coroutine APIs come from `kotlinx.coroutines`, scheduler APIs from `kotlinx.coroutines.test`, Flow APIs from `kotlinx.coroutines.flow`, `Test` from `org.junit`, assertions from `org.junit.Assert`, and `IOException` from `java.io`. Place test methods in a JUnit test class. Scheduling helpers and `currentTime` require `ExperimentalCoroutinesApi` opt-in; the `debounce` example also requires `FlowPreview`. See the [1.10.2 test module guide](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-test/README.md).

### `runTest` and virtual time

`runTest` is the main entry point from `kotlinx-coroutines-test`. It creates a `TestScope`, uses a `TestDispatcher` (`StandardTestDispatcher` by default), skips delays controlled by its scheduler and waits for ordinary child coroutines before returning.

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
@Test
fun `timer completes after one second`() = runTest {
    var completed = false

    launch {
        delay(1_000)
        completed = true
    }

    runCurrent()
    assertFalse(completed)

    advanceTimeBy(1_000)
    runCurrent()

    assertTrue(completed)
}
```

`advanceTimeBy(1_000)` moves virtual time forward and runs work scheduled before the target time. `runCurrent()` then executes work scheduled exactly at the current time. Other useful operations are:

- `runCurrent()` - run tasks scheduled for the current virtual time;
- `advanceTimeBy(duration)` - move virtual time by a specific amount;
- `advanceUntilIdle()` - run available work, advancing time until no foreground work remains; it stops when only `backgroundScope` work is left;
- `currentTime` - the scheduler's virtual time in milliseconds, not elapsed wall-clock time.

Use the narrowest operation that expresses the expectation. Calling `advanceUntilIdle()` everywhere can hide which step should complete the work.

`runTest` controls virtual time only for coroutines using its `TestCoroutineScheduler`. Switching to hardcoded `Dispatchers.IO` or `Dispatchers.Default` does not make their delays virtual. `Thread.sleep()` and blocking I/O are not skipped either. A custom scope can share a test dispatcher, but its lifetime still needs explicit management.

These boundary rules describe the modern `TestScope` APIs in 1.10.2, not the deprecated `TestCoroutineScope` behavior. See [advanceTimeBy](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/advance-time-by.html) and the [versioned scheduler implementation](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-test/common/src/TestCoroutineScheduler.kt).

### Test dispatchers and one scheduler

The two common dispatchers have different scheduling behavior:

- `StandardTestDispatcher` queues new coroutines and gives the test explicit control. It is a good default and exposes ordering assumptions.
- `UnconfinedTestDispatcher` eagerly enters top-level `launch` / `async` children of `runTest` until suspension. It does not guarantee a chosen order for arbitrary queued or nested coroutines and is not a general fix for races.

All test dispatchers in one scenario should share one scheduler. The parallel-request example below injects `StandardTestDispatcher(testScheduler)`. If eager collection is useful, use `UnconfinedTestDispatcher(testScheduler)` with the same scheduler. See the [dispatcher contracts](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-test/common/src/TestCoroutineDispatchers.kt).

Inject dispatchers or an owner-managed scope instead of hiding real dispatchers inside the component. For local tests using Main, call `Dispatchers.setMain(testDispatcher)` before constructing the component; subsequently created `runTest` scopes and test dispatchers with no explicit scheduler use Main's scheduler. Already-created dispatchers keep theirs. Always finish owned work and call `Dispatchers.resetMain()` in teardown. See [ViewModel Testing](viewmodel-testing.md) for the JUnit rule.

If callers must know when launched work finishes, prefer a suspending API or return a completion handle. A test that can only guess when background work is done often exposes an unclear production API.

### Two concurrent requests {#parallel-requests}

The injected dispatcher keeps the fake requests on the test scheduler. Both start at time zero and suspend for 100 and 300 ms. Assert before the first completion, after it, and after both requests; `advanceTimeBy` leaves exact-boundary tasks for `runCurrent()`.

```kotlin
private class TimedApi(private val dispatcher: CoroutineDispatcher) {
    suspend fun fetch(value: String, millis: Long): String = withContext(dispatcher) {
        delay(millis)
        value
    }
}

@OptIn(ExperimentalCoroutinesApi::class)
@Test
fun parallelRequestsExposeIntermediateResults() = runTest {
    val api = TimedApi(StandardTestDispatcher(testScheduler))
    val completed = mutableListOf<String>()
    val result = async {
        val first = async { api.fetch("first", 100).also { completed += it } }
        val second = async { api.fetch("second", 300).also { completed += it } }
        first.await() to second.await()
    }

    assertEquals(emptyList<String>(), completed)
    runCurrent()
    advanceTimeBy(99)
    assertTrue(completed.isEmpty())
    assertFalse(result.isCompleted)

    advanceTimeBy(1)
    assertEquals(100L, currentTime)
    assertTrue(completed.isEmpty())
    runCurrent()
    assertEquals(listOf("first"), completed)
    assertFalse(result.isCompleted)

    advanceTimeBy(200)
    assertEquals(listOf("first"), completed)
    runCurrent()
    assertEquals(listOf("first", "second"), completed)
    assertEquals("first" to "second", result.await())
    assertEquals(300L, currentTime)
}
```

With only these delays and concurrent starts, total virtual time is 300 ms, not 400 ms. The fake isolates scheduling and orchestration; it does not test real network behavior, blocking I/O or dispatcher performance. The default test dispatcher executes on a single thread. These assertions check the shown interleaving, not thread safety or every possible cross-thread race.

### Failure and cancellation

Test failures as observable results: a returned error, thrown exception or error state. Assert the expected exception explicitly rather than catching errors only to make the test pass.

For cancellation-sensitive code, cancel the job and verify the relevant cleanup or absence of later output. The code under test must cooperate with cancellation; CPU-heavy loops need suspension points or explicit checks such as `ensureActive()`.

### Timeout, cancellation and cleanup {#timeout-cancellation}

An operation timeout such as `withTimeoutOrNull(200)` uses virtual time on a test dispatcher. It returns `null` on its own timeout; `withTimeout` instead throws `TimeoutCancellationException`. External cancellation still propagates. Neither forcibly interrupts arbitrary blocking code.

The success case finishes at 100 ms before the 200 ms deadline. The slow case would publish at 300 ms, but is cancelled at 200 ms. Distinct boundaries avoid relying on an ordering tie between completion and timeout. Wait for completion before checking `finally`, then advance beyond the original finish time to detect a late publication:

```kotlin
private class FakeResource : AutoCloseable {
    var closed = false
        private set

    override fun close() { closed = true }
}

@OptIn(ExperimentalCoroutinesApi::class)
@Test
fun requestFinishesBeforeDeadline() = runTest {
    val resource = FakeResource()
    val result = async {
        withTimeoutOrNull(200) {
            try {
                delay(100)
                "OK"
            } finally {
                resource.close()
            }
        }
    }

    runCurrent()
    advanceTimeBy(100)
    assertFalse(result.isCompleted)
    assertFalse(resource.closed)
    runCurrent()
    assertEquals("OK", result.await())
    assertTrue(resource.closed)
    assertEquals(100L, currentTime)
}

@OptIn(ExperimentalCoroutinesApi::class)
@Test
fun timeoutCancelsOperationAndPreventsLateResult() = runTest {
    val published = mutableListOf<String>()
    val resource = FakeResource()
    lateinit var operation: Job
    val result = async {
        withTimeoutOrNull(200) {
            operation = currentCoroutineContext().job
            try {
                delay(300)
                published += "late"
                "late"
            } finally {
                resource.close()
            }
        }
    }

    runCurrent()
    advanceTimeBy(200)
    assertFalse(resource.closed)
    runCurrent()
    assertNull(result.await())
    assertTrue(operation.isCancelled)
    assertTrue(resource.closed)
    advanceTimeBy(200)
    runCurrent()
    assertTrue(published.isEmpty())
}
```

The separate `runTest(timeout = ...)` guard is a real-time limit for the test body, 60 seconds by default in 1.10.2. It protects the test runner; increasing it does not change a business deadline or make blocking work virtual. Cancellation remains cooperative, so this guard cannot forcibly stop non-cooperative code. See [runTest](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/run-test.html).

### Retry attempts and intervals {#retry-timing}

This fake fails immediately for the configured number of calls. Its clock reads `currentTime`. The Flow retries only `IOException`, at most twice after the initial attempt, with fixed 200 ms backoff. Three total attempts therefore start at 0, 200 and 400 ms. `attempt` in `retryWhen` is zero-based; it is not the total call count.

```kotlin
private class FlakySource(
    private val failures: Int,
    private val now: () -> Long,
    val error: Exception = IOException("expected"),
) {
    val callTimes = mutableListOf<Long>()

    suspend fun fetch(): String {
        callTimes += now()
        if (callTimes.size <= failures) throw error
        return "OK"
    }
}

private fun retrying(source: FlakySource): Flow<String> =
    flow { emit(source.fetch()) }.retryWhen { cause, attempt ->
        if (cause !is IOException || attempt >= 2) return@retryWhen false
        delay(200)
        true
    }

@OptIn(ExperimentalCoroutinesApi::class)
@Test
fun retrySucceedsAtExpectedIntervals() = runTest {
    val source = FlakySource(failures = 2, now = { currentTime })
    val result = async { retrying(source).single() }
    runCurrent()
    assertEquals(listOf(0L), source.callTimes)

    advanceTimeBy(200)
    assertEquals(listOf(0L), source.callTimes)
    runCurrent()
    assertEquals(listOf(0L, 200L), source.callTimes)
    assertFalse(result.isCompleted)

    advanceTimeBy(200)
    runCurrent()
    assertEquals("OK", result.await())
    assertEquals(listOf(0L, 200L, 400L), source.callTimes)
}

@OptIn(ExperimentalCoroutinesApi::class)
@Test
fun retryStopsAtAttemptLimit() = runTest {
    val source = FlakySource(failures = Int.MAX_VALUE, now = { currentTime })
    val failure = async {
        try {
            retrying(source).single()
            null
        } catch (error: IOException) {
            error
        }
    }
    advanceUntilIdle()
    assertSame(source.error, failure.await())
    assertEquals(listOf(0L, 200L, 400L), source.callTimes)
    assertEquals(400L, currentTime)
}

@OptIn(ExperimentalCoroutinesApi::class)
@Test
fun cancellationDuringBackoffStopsFurtherAttempts() = runTest {
    val source = FlakySource(failures = Int.MAX_VALUE, now = { currentTime })
    val task = launch { retrying(source).collect() }
    runCurrent()
    advanceTimeBy(100)
    task.cancelAndJoin()
    advanceTimeBy(1_000)
    runCurrent()
    assertTrue(task.isCancelled)
    assertEquals(listOf(0L), source.callTimes)
}

@OptIn(ExperimentalCoroutinesApi::class)
@Test
fun cancellationExceptionIsNotRetried() = runTest {
    val source = FlakySource(
        failures = Int.MAX_VALUE,
        now = { currentTime },
        error = CancellationException("expected"),
    )
    val task = launch { retrying(source).collect() }
    task.join()
    assertTrue(task.isCancelled)
    assertEquals(listOf(0L), source.callTimes)
}
```

The exhaustion test catches only the expected `IOException` inside the result-producing coroutine and asserts the same failure. Cancellation is neither converted into success nor retried: one test cancels during backoff, and another checks that the policy rejects an explicitly thrown `CancellationException`. Cancellation of the collecting job bypasses the retry predicate, but in 1.10.2 an exception thrown by an otherwise active upstream can reach it, even if its type is `CancellationException`. Keep the predicate limited to retryable failures rather than returning `true` for every exception; see the [versioned error-operator implementation](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-core/common/src/flow/operators/Errors.kt).

Fixed delays make the policy deterministic; if production uses jitter, inject a controlled source of jitter. Retry only work whose repetition is safe. See [Flow retry semantics](../coroutines-flow/flow-operators.md) and [retryWhen](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/retry-when.html).

### Deterministic Job hierarchy checks

These JUnit 4 tests cover the hierarchies in [Coroutine Scopes & Cancellation](../coroutines-flow/scopes-cancellation.md), using the dependencies and opt-ins above.

Every dispatcher shares `testScheduler`; `runCurrent()` starts the children before assertions or failure signals. `awaitCancellation()` keeps a task alive without real-time delays. Independent jobs and tasks are cancelled and joined in `finally`, even if an assertion fails.

The deliberately failing `launch` with an independent supervisor reports to its handler. A direct child of `supervisorScope` also uses an explicit handler, and the tests assert the reported exception. In the `withContext` case, the scoped call rethrows the expected exception to `try/catch`. These handlers record terminal failures; they do not recover the failed coroutines. Do not install a `CoroutineExceptionHandler` on `TestScope` itself to hide failures. Unexpected exceptions must fail the test. See the [test module documentation](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-test/README.md).

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class HierarchyChecks {
    @Test
    fun independentJobSurvivesOwnerCancellation() = runTest {
        val owner = Job()
        val independent = Job()
        val scope = CoroutineScope(owner + StandardTestDispatcher(testScheduler))
        val task = scope.launch(independent) { awaitCancellation() }
        try {
            runCurrent()
            assertTrue(independent.children.any { it === task })
            owner.cancelAndJoin()
            runCurrent()
            assertTrue(task.isActive)
        } finally {
            task.cancelAndJoin()
            independent.cancelAndJoin()
            owner.cancelAndJoin()
        }
    }

    @Test
    fun inheritedJobIsCancelledWithOwner() = runTest {
        val owner = Job()
        val scope = CoroutineScope(owner + StandardTestDispatcher(testScheduler))
        val task = scope.launch { awaitCancellation() }
        try {
            runCurrent()
            assertTrue(owner.children.any { it === task })
            owner.cancelAndJoin()
            assertTrue(task.isCancelled)
            assertTrue(task.isCompleted)
        } finally {
            task.cancelAndJoin()
            owner.cancelAndJoin()
        }
    }

    @Test
    fun supervisorArgumentDoesNotIsolateGrandchildren() = runTest {
        val owner = Job()
        val independent = SupervisorJob()
        val scope = CoroutineScope(owner + StandardTestDispatcher(testScheduler))
        val expected = IllegalStateException("expected")
        val errors = mutableListOf<Throwable>()
        val handler = CoroutineExceptionHandler { _, error -> errors += error }
        val fail = CompletableDeferred<Unit>()
        lateinit var sibling: Job
        val outer = scope.launch(independent + handler) {
            sibling = launch { awaitCancellation() }
            launch { fail.await(); throw expected }
        }
        try {
            runCurrent()
            assertTrue(sibling.isActive)
            assertTrue(independent.children.any { it === outer })
            assertTrue(outer.children.any { it === sibling })
            fail.complete(Unit)
            runCurrent()
            assertTrue(outer.isCancelled)
            assertTrue(sibling.isCancelled)
            assertTrue(independent.isActive)
            assertTrue(owner.isActive)
            assertEquals(listOf(expected), errors)
        } finally {
            outer.cancelAndJoin()
            independent.cancelAndJoin()
            owner.cancelAndJoin()
            fail.cancel()
        }
    }

    @Test
    fun supervisorScopeIsolatesImmediateChildFailure() = runTest {
        val expected = IllegalStateException("expected")
        val errors = mutableListOf<Throwable>()
        val handler = CoroutineExceptionHandler { _, error -> errors += error }
        val fail = CompletableDeferred<Unit>()
        lateinit var failed: Job
        lateinit var sibling: Job
        val parent = launch {
            supervisorScope {
                failed = launch(handler) { fail.await(); throw expected }
                sibling = launch { awaitCancellation() }
            }
        }
        try {
            runCurrent()
            assertTrue(sibling.isActive)
            fail.complete(Unit)
            runCurrent()
            assertTrue(failed.isCancelled)
            assertTrue(sibling.isActive)
            assertTrue(parent.isActive)
            assertEquals(listOf(expected), errors)
            parent.cancelAndJoin()
            assertTrue(sibling.isCancelled)
        } finally {
            parent.cancelAndJoin()
            fail.cancel()
        }
    }

    @Test
    fun cancellingCallerCancelsBothSupervisedChildren() = runTest {
        val children = mutableListOf<Job>()
        val parent = launch {
            supervisorScope {
                repeat(2) { children += launch { awaitCancellation() } }
            }
        }
        try {
            runCurrent()
            assertEquals(2, children.size)
            assertTrue(children.all { it.isActive })
            parent.cancelAndJoin()
            assertTrue(children.all { it.isCancelled && it.isCompleted })
        } finally {
            parent.cancelAndJoin()
        }
    }

    @Test
    fun withContextSupervisorDoesNotIsolateChildren() = runTest {
        val independent = SupervisorJob()
        val expected = IllegalStateException("expected")
        lateinit var sibling: Job
        try {
            try {
                withContext(independent) {
                    sibling = launch(start = CoroutineStart.UNDISPATCHED) {
                        awaitCancellation()
                    }
                    launch { throw expected }
                }
                fail("withContext must throw")
            } catch (error: IllegalStateException) {
                assertSame(expected, error)
            }
            assertTrue(sibling.isCancelled)
            assertTrue(independent.isActive)
        } finally {
            independent.cancelAndJoin()
        }
    }
}
```

## Testing Flow

### Finite cold flows

For a finite flow, collect a terminal result with `toList()`, `first()` or `single()`:

```kotlin
@Test
fun `flow maps all values`() = runTest {
    val values = flowOf(1, 2, 3)
        .map { it * 2 }
        .toList()

    assertEquals(listOf(2, 4, 6), values)
}
```

Use `first()` when only the first matching value is part of the contract. Use `single()` only when the flow must emit exactly one element and complete.

### Hot and never-ending flows

For `StateFlow`, `SharedFlow` and other long-running streams, use Turbine or launch a collector that the test cancels. Turbine's `test` extension comes from `app.cash.turbine` and requires the separate `app.cash.turbine:turbine` test dependency. It makes subscription, assertions and cleanup explicit:

```kotlin
@Test
fun `state exposes loaded items`() = runTest {
    val viewModel = ItemsViewModel(FakeItemsRepository())

    viewModel.uiState.test {
        assertEquals(ItemsUiState.Loading, awaitItem())

        viewModel.load()

        assertEquals(
            ItemsUiState.Content(listOf("A", "B")),
            awaitItem(),
        )
        cancelAndIgnoreRemainingEvents()
    }
}
```

Subscribe before triggering a `SharedFlow` with `replay = 0`, because it does not retain values for future subscribers. `StateFlow` always exposes its current value, suppresses updates equal to the current value and conflates rapid updates, so collectors are not guaranteed to observe every intermediate assignment.

### A long-lived collector and explicit cleanup {#background-collector}

Ordinary children must complete before `runTest` returns; an infinite collector can prevent that. `backgroundScope` shares the test scheduler and is automatically cancelled when the test finishes. `runCurrent()` and `advanceTimeBy()` run its tasks normally, but `advanceUntilIdle()` stops when only background work remains. It does not mean every background task has finished. See [backgroundScope](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/-test-scope/background-scope.html).

This test starts the subscription explicitly before publishing. Value `0` is lost because `replay = 0` and no subscriber exists yet. After cancellation, value `3` is also not retained:

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
@Test
fun collectorSubscribesBeforeEventsAndCleansUp() = runTest {
    val events = MutableSharedFlow<Int>(replay = 0)
    val received = mutableListOf<Int>()
    var cleanedUp = false
    events.emit(0)

    val collector = backgroundScope.launch(StandardTestDispatcher(testScheduler)) {
        try {
            events.collect { received += it }
        } finally {
            cleanedUp = true
        }
    }
    assertEquals(0, events.subscriptionCount.value)
    runCurrent()
    assertEquals(1, events.subscriptionCount.value)
    events.emit(1)
    events.emit(2)
    runCurrent()
    assertEquals(listOf(1, 2), received)

    collector.cancelAndJoin()
    assertTrue(cleanedUp)
    assertEquals(0, events.subscriptionCount.value)
    events.emit(3)
    runCurrent()
    assertEquals(listOf(1, 2), received)
}
```

Automatic end-of-test cancellation is useful for a test-owned collector. To assert cleanup during the test, cancel and join first, as above. Inject `backgroundScope` as an external owner only when that longer lifetime matches the production contract; do not use it to hide a production lifecycle leak. See the [SharedFlow contract](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/).

For a `StateFlow` created with `stateIn(WhileSubscribed(...))`, keep an active collector while asserting `.value`; otherwise the upstream may never start.

### Time-based operators

Test `debounce`, timeout and retry delays with virtual time, not real waiting. Here the collector is active before either input; the test checks silence just before the 400 ms output boundary and output after running tasks on that boundary:

```kotlin
@OptIn(ExperimentalCoroutinesApi::class, FlowPreview::class)
@Test
fun debounceEmitsOnlyLatestValueAtBoundary() = runTest {
    val input = MutableSharedFlow<String>()
    val received = mutableListOf<String>()
    val collector = backgroundScope.launch {
        input.debounce(300).collect { received += it }
    }
    runCurrent()
    assertEquals(1, input.subscriptionCount.value)
    input.emit("a")
    advanceTimeBy(100)
    input.emit("ab")
    runCurrent()
    advanceTimeBy(299)
    assertTrue(received.isEmpty())
    advanceTimeBy(1)
    assertTrue(received.isEmpty())
    runCurrent()
    assertEquals(400L, currentTime)
    assertEquals(listOf("ab"), received)
    collector.cancelAndJoin()
}
```

The operator and the test must use dispatchers backed by the same scheduler. If production code switches to a real dispatcher, virtual time cannot control that part.

## Avoid real-time waiting

Do not use `Thread.sleep()` or arbitrary delays to wait "just in case". They slow the suite and make results depend on CPU load and CI speed. Coroutine tests should use virtual time or completion signals. UI tests should use Espresso idling resources, Compose synchronization, `mainClock` or condition-based waiting APIs.

## Related topics { data-search-exclude }

- [Testing Strategy](strategy.md)
- [ViewModel Testing](viewmodel-testing.md)
- [Flow Basics](../coroutines-flow/flow-basics.md)
- [StateFlow & SharedFlow](../coroutines-flow/stateflow-sharedflow.md)
- [Coroutine Scopes & Cancellation](../coroutines-flow/scopes-cancellation.md)
