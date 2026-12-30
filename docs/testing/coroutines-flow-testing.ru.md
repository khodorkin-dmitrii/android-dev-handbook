# Тестирование Coroutines и Flow

В coroutine tests нужно контролировать порядок выполнения, виртуальное время и завершение работы. При тестировании Flow также нужна явная стратегия collection, потому что поток может быть cold, hot, конечным или бесконечным.

Одной обёртки `runTest` недостаточно для проверки времени. Подготовьте управляемый источник, продвигайтесь к значимым временным границам и проверяйте промежуточные состояния, отмену и очистку.

## Тестирование coroutines

### Зависимости и версия API

В этом репозитории документации нет Kotlin-сборки и закреплённой версии корутин. Примеры ниже используют семантику kotlinx.coroutines **1.10.2** и JUnit 4. В JVM-модуле тестов приложения согласуйте версии core и test:

```kotlin
dependencies {
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2")
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.10.2")
    testImplementation("junit:junit:4.13.2")
}
```

Обычные imports в сниппетах опущены: API корутин находятся в `kotlinx.coroutines`, API scheduler - в `kotlinx.coroutines.test`, Flow API - в `kotlinx.coroutines.flow`, `Test` - в `org.junit`, assertions - в `org.junit.Assert`, а `IOException` - в `java.io`. Тестовые методы размещаются в JUnit test class. Scheduling helpers и `currentTime` требуют opt-in `ExperimentalCoroutinesApi`, а пример с `debounce` дополнительно требует `FlowPreview`. См. [руководство тестового модуля 1.10.2](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-test/README.md).

### `runTest` и виртуальное время

`runTest` - основная точка входа из `kotlinx-coroutines-test`. Он создаёт `TestScope`, использует `TestDispatcher` (по умолчанию `StandardTestDispatcher`), пропускает задержки под управлением scheduler и перед завершением ждёт обычные дочерние корутины.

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

`advanceTimeBy(1_000)` продвигает виртуальное время и выполняет работу, запланированную до целевой отметки. Затем `runCurrent()` выполняет задачи, назначенные точно на текущее время. Другие полезные операции:

- `runCurrent()` - выполнить задачи на текущей отметке виртуального времени;
- `advanceTimeBy(duration)` - продвинуть виртуальное время на указанный интервал;
- `advanceUntilIdle()` - выполнять доступную работу с продвижением времени, пока не останется только работа `backgroundScope` либо очередь не опустеет;
- `currentTime` - виртуальное время scheduler в миллисекундах, а не реально затраченное время.

Используйте самую узкую операцию, выражающую ожидание теста. Повсеместный `advanceUntilIdle()` может скрыть, какой именно шаг должен завершить работу.

`runTest` управляет виртуальным временем только для корутин, использующих его `TestCoroutineScheduler`. Переход на жёстко заданные `Dispatchers.IO` или `Dispatchers.Default` не делает их задержки виртуальными. `Thread.sleep()` и блокирующий I/O тоже не пропускаются. Собственный scope может использовать общий test dispatcher, но его временем жизни всё равно нужно управлять явно.

Эти правила временных границ относятся к современным API `TestScope` в 1.10.2, а не к устаревшему `TestCoroutineScope`. См. [advanceTimeBy](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/advance-time-by.html) и [реализацию scheduler для этой версии](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-test/common/src/TestCoroutineScheduler.kt).

### Test dispatchers и единый scheduler

Два основных dispatcher имеют разное поведение:

- `StandardTestDispatcher` ставит новые корутины в очередь и оставляет управление тесту. Это хороший вариант по умолчанию, который делает предположения о порядке заметными.
- `UnconfinedTestDispatcher` сразу входит в `launch` / `async`, запущенные непосредственно из `runTest`, до приостановки. Он не гарантирует выбранный порядок для произвольных задач в очереди или вложенных корутин и не является универсальным исправлением гонок.

Все тестовые dispatchers одного сценария должны разделять один scheduler. В примере параллельных запросов ниже передаётся `StandardTestDispatcher(testScheduler)`. Если нужен немедленный запуск collection, используйте `UnconfinedTestDispatcher(testScheduler)` с тем же scheduler. См. [контракты диспетчеров](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-test/common/src/TestCoroutineDispatchers.kt).

Передавайте dispatcher или scope с явным владельцем, а не скрывайте реальные dispatchers внутри компонента. В локальных тестах с Main вызывайте `Dispatchers.setMain(testDispatcher)` до создания компонента; созданные после этого scopes `runTest` и тестовые dispatchers без явно указанного scheduler используют scheduler Main. Уже созданные dispatchers сохраняют свой. Всегда завершайте работу, которой владеет тест, и вызывайте `Dispatchers.resetMain()` в teardown. Готовое JUnit rule приведено в [Тестировании ViewModel](viewmodel-testing.md).

Если вызывающей стороне нужно знать о завершении запущенной работы, лучше сделать API приостанавливаемым или вернуть объект завершения. Тест, вынужденный угадывать момент окончания фоновой работы, часто указывает на неясный production API.

### Два конкурентных запроса {#parallel-requests}

Переданный dispatcher удерживает fake-запросы на scheduler теста. Оба стартуют в нулевой момент и приостанавливаются на 100 и 300 мс. Проверяйте состояние до первого завершения, после него и после обоих запросов; задачи точно на границе `advanceTimeBy` оставляет для `runCurrent()`.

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

При одновременном старте и только этих задержках суммарное виртуальное время равно 300 мс, а не 400 мс. Fake изолирует планирование и координацию; он не проверяет настоящую сеть, блокирующий I/O или производительность dispatcher. По умолчанию test dispatcher выполняет код на одном потоке. Эти assertions проверяют показанное чередование выполнения, а не потокобезопасность или все возможные межпоточные гонки.

### Ошибки и отмена

Проверяйте ошибку как наблюдаемый результат: возвращённое значение, выброшенное исключение или error state. Явно проверяйте ожидаемое исключение, а не перехватывайте ошибки только ради успешного завершения теста.

Для кода, чувствительного к cancellation, отмените job и проверьте нужную очистку либо отсутствие последующего результата. Тестируемый код должен поддерживать cooperative cancellation; CPU-intensive циклам нужны suspension points или явные проверки вроде `ensureActive()`.

### Timeout, отмена и очистка {#timeout-cancellation}

Timeout операции, например `withTimeoutOrNull(200)`, на test dispatcher использует виртуальное время. При собственном timeout он возвращает `null`; `withTimeout` вместо этого выбрасывает `TimeoutCancellationException`. Внешняя отмена распространяется дальше. Ни один вариант не прерывает произвольный блокирующий код принудительно.

Успешная операция заканчивается на 100 мс до deadline 200 мс. Медленная должна была опубликовать результат на 300 мс, но отменяется на 200 мс. Разные границы позволяют не зависеть от порядка задач при совпадении завершения и timeout. Дождитесь завершения перед проверкой `finally`, затем продвиньтесь за первоначальный момент окончания, чтобы обнаружить позднюю публикацию:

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

Отдельный защитный `runTest(timeout = ...)` ограничивает реальное время выполнения тела теста; по умолчанию в 1.10.2 это 60 секунд. Он защищает test runner: увеличение лимита не меняет бизнес-deadline и не делает блокирующую работу виртуальной. Отмена остаётся кооперативной, поэтому защитный timeout не может принудительно остановить код, не реагирующий на отмену. См. [runTest](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/run-test.html).

### Число попыток и интервалы retry {#retry-timing}

Fake сразу завершается ошибкой заданное число вызовов. Его часы читают `currentTime`. Flow повторяет только `IOException`, максимум дважды после первоначальной попытки, с фиксированным backoff 200 мс. Поэтому три вызова начинаются на 0, 200 и 400 мс. `attempt` в `retryWhen` отсчитывается с нуля и не равен общему числу вызовов.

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

Тест исчерпания лимита перехватывает только ожидаемый `IOException` внутри корутины, возвращающей результат, и проверяет именно это исключение. Отмена не превращается в успех и не запускает retry: один тест отменяет работу во время backoff, другой проверяет, что политика отвергает явно выброшенный `CancellationException`. Отмена collecting job обходит predicate retry, но в 1.10.2 исключение из ещё активного upstream может попасть в него, даже если имеет тип `CancellationException`. Ограничивайте predicate ошибками, для которых разрешён повтор, вместо безусловного `true`; см. [реализацию операторов ошибок для этой версии](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-core/common/src/flow/operators/Errors.kt).

Фиксированные задержки делают политику детерминированной; если в приложении есть jitter, передавайте управляемый источник jitter. Повторяйте только операции, для которых это безопасно. См. [семантику retry во Flow](../coroutines-flow/flow-operators.md) и [retryWhen](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/retry-when.html).

### Детерминированные проверки иерархии Job

Эти JUnit 4 тесты проверяют иерархии из статьи [Coroutine Scopes & Cancellation](../coroutines-flow/scopes-cancellation.md) с зависимостями и opt-ins, указанными выше.

Все dispatchers используют `testScheduler`; `runCurrent()` запускает детей до проверок или сигнала сбоя. `awaitCancellation()` удерживает задачу активной без реальных задержек. Независимые job и задачи отменяются с ожиданием завершения в `finally`, даже при падении проверки.

Намеренно падающий `launch` с независимым supervisor передаёт исключение своему handler. Непосредственный ребёнок `supervisorScope` тоже получает явный handler, а тесты проверяют зарегистрированное исключение. В случае `withContext` scoped-вызов передаёт ожидаемое исключение в `try/catch`. Эти handlers фиксируют сбой, а не восстанавливают упавшие корутины. Не устанавливайте `CoroutineExceptionHandler` на сам `TestScope`, чтобы скрыть ошибки. Неожиданные исключения должны приводить к падению теста. См. [документацию тестового модуля](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-test/README.md).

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

## Тестирование Flow

### Конечные cold flows

Для конечного потока получите терминальный результат через `toList()`, `first()` или `single()`:

```kotlin
@Test
fun `flow maps all values`() = runTest {
    val values = flowOf(1, 2, 3)
        .map { it * 2 }
        .toList()

    assertEquals(listOf(2, 4, 6), values)
}
```

Используйте `first()`, если частью контракта является только первое подходящее значение. `single()` подходит лишь тогда, когда поток обязан выдать ровно один элемент и завершиться.

### Hot и бесконечные flows

Для `StateFlow`, `SharedFlow` и других долгоживущих потоков используйте Turbine или запускайте collector, который тест затем отменяет. Расширение `test` относится к `app.cash.turbine` и требует отдельной тестовой зависимости `app.cash.turbine:turbine`. Turbine делает подписку, проверки и завершение явными:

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

Подпишитесь до запуска действия для `SharedFlow` с `replay = 0`, поскольку он не хранит значения для будущих subscribers. `StateFlow` всегда предоставляет текущее значение, не отправляет обновление, равное текущему, и объединяет быстрые изменения, поэтому collector не обязан увидеть каждое промежуточное присваивание.

### Долгоживущий collector и явная очистка {#background-collector}

Обычные дети должны завершиться до возврата из `runTest`; бесконечный collector может этому помешать. `backgroundScope` разделяет scheduler теста и автоматически отменяется в конце теста. `runCurrent()` и `advanceTimeBy()` выполняют его задачи обычным образом, но `advanceUntilIdle()` останавливается, когда остаётся только фоновая работа. Это не означает завершения всех фоновых задач. См. [backgroundScope](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/-test-scope/background-scope.html).

Тест явно запускает подписку до публикации. Значение `0` теряется, потому что `replay = 0` и подписчиков ещё нет. После отмены значение `3` тоже не сохраняется:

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

Автоматическая отмена в конце полезна для collector, принадлежащего тесту. Чтобы проверить очистку во время теста, сначала отмените задачу и дождитесь её завершения, как выше. Передавайте `backgroundScope` внешним владельцем только тогда, когда такое время жизни соответствует production-контракту; не скрывайте с его помощью утечку задач в приложении. См. [контракт SharedFlow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/).

Для `StateFlow`, созданного через `stateIn(WhileSubscribed(...))`, сохраняйте активный collector во время проверки `.value`, иначе upstream может не запуститься.

### Операторы, зависящие от времени

Проверяйте `debounce`, timeout и задержки retry через виртуальное время, а не реальное ожидание. Здесь collector активен до обоих входных событий; тест проверяет отсутствие результата перед границей 400 мс и появление результата после выполнения задач на этой границе:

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

Оператор и тест должны использовать dispatchers на одном scheduler. Если production-код переключается на реальный dispatcher, виртуальное время не сможет управлять этой частью.

## Отказ от ожидания реального времени

Не используйте `Thread.sleep()` и произвольные задержки для ожидания «на всякий случай». Они замедляют набор и делают результат зависимым от нагрузки CPU и скорости CI. Coroutine tests должны использовать виртуальное время или сигналы завершения. UI tests должны опираться на idling resources Espresso, синхронизацию Compose, `mainClock` или APIs ожидания условий.

## Связанные темы { data-search-exclude }

- [Стратегия тестирования](strategy.md)
- [Тестирование ViewModel](viewmodel-testing.md)
- [Основы Flow](../coroutines-flow/flow-basics.md)
- [StateFlow и SharedFlow](../coroutines-flow/stateflow-sharedflow.md)
- [Coroutine scopes и cancellation](../coroutines-flow/scopes-cancellation.md)
