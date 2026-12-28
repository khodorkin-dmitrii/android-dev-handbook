# Coroutines & Flow Testing

Coroutine tests should control execution order, virtual time and completion. Flow tests additionally need an explicit collection strategy because a stream may be cold, hot, finite or never-ending.

## Testing coroutines

### `runTest` and virtual time

`runTest` is the main entry point from `kotlinx-coroutines-test`. It creates a `TestScope`, uses a `TestDispatcher`, skips delays controlled by its scheduler and waits for child coroutines before returning.

```kotlin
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
- `advanceUntilIdle()` - run scheduled work until no tasks remain.

Use the narrowest operation that expresses the expectation. Calling `advanceUntilIdle()` everywhere can hide which step should complete the work.

`runTest` controls virtual time only for coroutines using its `TestCoroutineScheduler`. Work on real dispatchers or threads remains outside virtual time and can make tests slow or flaky. A custom scope can share a test dispatcher, but its lifetime still needs explicit management.

### Test dispatchers and one scheduler

The two common dispatchers have different scheduling behavior:

- `StandardTestDispatcher` queues new coroutines and gives the test explicit control. It is a good default and exposes ordering assumptions.
- `UnconfinedTestDispatcher` starts new coroutines eagerly until their first suspension. It can simplify basic collection tests, but does not reproduce production ordering.

All `TestDispatcher` instances in one test should share the same scheduler:

```kotlin
@Test
fun `repository finishes initialization`() = runTest {
    val ioDispatcher = StandardTestDispatcher(testScheduler)
    val repository = UserRepository(ioDispatcher)

    repository.initialize()
    advanceUntilIdle()

    assertTrue(repository.isInitialized)
}
```

Inject dispatchers or a dispatcher provider instead of hardcoding `Dispatchers.IO` or `Dispatchers.Default`. For local tests of code using `Dispatchers.Main`, replace Main with a `TestDispatcher` and reset it after the test. See [ViewModel Testing](viewmodel-testing.md) for a reusable JUnit rule.

If callers must know when launched work finishes, prefer a suspending API or return a completion handle. A test that can only guess when background work is done often exposes an unclear production API.

### Failure and cancellation

Test failures as observable results: a returned error, thrown exception or error state. Use `assertFailsWith` for an exception contract and avoid catching exceptions only to make the test pass.

For cancellation-sensitive code, cancel the job and verify the relevant cleanup or absence of later output. The code under test must cooperate with cancellation; CPU-heavy loops need suspension points or explicit checks such as `ensureActive()`.

### Deterministic Job hierarchy checks

These JUnit 4 tests cover the hierarchies in [Coroutine Scopes & Cancellation](../coroutines-flow/scopes-cancellation.md). Use matching `kotlinx-coroutines-core` and `kotlinx-coroutines-test` versions and JUnit 4.13.2 in test dependencies. This documentation repository has no Kotlin build or pinned coroutine version; the examples target kotlinx.coroutines 1.10.2 APIs.

Every dispatcher shares `testScheduler`; `runCurrent()` starts the children before assertions or failure signals. `awaitCancellation()` keeps a task alive without real-time delays. Independent jobs and tasks are cancelled and joined in `finally`, even if an assertion fails.

The deliberately failing `launch` with an independent supervisor reports to its handler. A direct child of `supervisorScope` also uses an explicit handler, and the tests assert the reported exception. In the `withContext` case, the scoped call rethrows the expected exception to `try/catch`. These handlers record terminal failures; they do not recover the failed coroutines. Do not install a `CoroutineExceptionHandler` on `TestScope` itself to hide failures. Unexpected exceptions must fail the test. See the [test module documentation](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-test/README.md).

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.test.*
import org.junit.Assert.*
import org.junit.Test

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

For `StateFlow`, `SharedFlow` and other long-running streams, use Turbine or launch a collector that the test cancels. Turbine makes subscription, assertions and cleanup explicit:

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

When manual collection must continue for the whole test, launch it in `backgroundScope`. `runTest` cancels that scope at the end, preventing an infinite collector from blocking completion:

```kotlin
val values = mutableListOf<Int>()
backgroundScope.launch(UnconfinedTestDispatcher(testScheduler)) {
    repository.scores.toList(values)
}
```

For a `StateFlow` created with `stateIn(WhileSubscribed(...))`, keep an active collector while asserting `.value`; otherwise the upstream may never start.

### Time-based operators

Test `debounce`, `timeout`, retry delays and similar operators with virtual time, not real waiting:

```kotlin
@Test
fun `debounce emits latest value`() = runTest {
    val input = MutableSharedFlow<String>()

    input.debounce(300).test {
        input.emit("a")
        advanceTimeBy(100)
        input.emit("ab")

        advanceTimeBy(300)
        runCurrent()

        assertEquals("ab", awaitItem())
        cancelAndIgnoreRemainingEvents()
    }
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
