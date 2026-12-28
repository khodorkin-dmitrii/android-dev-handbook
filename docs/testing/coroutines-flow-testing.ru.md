# Тестирование Coroutines и Flow

В coroutine tests нужно контролировать порядок выполнения, виртуальное время и завершение работы. При тестировании Flow также нужна явная стратегия collection, потому что поток может быть cold, hot, конечным или бесконечным.

## Тестирование coroutines

### `runTest` и виртуальное время

`runTest` - основная точка входа из `kotlinx-coroutines-test`. Он создаёт `TestScope`, использует `TestDispatcher`, пропускает задержки под управлением scheduler и перед завершением ждёт дочерние корутины.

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

`advanceTimeBy(1_000)` продвигает виртуальное время и выполняет работу, запланированную до целевой отметки. Затем `runCurrent()` выполняет задачи, назначенные точно на текущее время. Другие полезные операции:

- `runCurrent()` - выполнить задачи на текущей отметке виртуального времени;
- `advanceTimeBy(duration)` - продвинуть виртуальное время на указанный интервал;
- `advanceUntilIdle()` - выполнять запланированную работу, пока очередь не опустеет.

Используйте самую узкую операцию, выражающую ожидание теста. Повсеместный `advanceUntilIdle()` может скрыть, какой именно шаг должен завершить работу.

`runTest` управляет виртуальным временем только для корутин, использующих его `TestCoroutineScheduler`. Работа на реальных dispatchers или потоках остаётся за пределами виртуального времени и может сделать тест медленным или flaky. Собственный scope может использовать общий test dispatcher, но его временем жизни всё равно нужно управлять явно.

### Test dispatchers и единый scheduler

Два основных dispatcher имеют разное поведение:

- `StandardTestDispatcher` ставит новые корутины в очередь и оставляет управление тесту. Это хороший вариант по умолчанию, который делает предположения о порядке заметными.
- `UnconfinedTestDispatcher` сразу запускает новую корутину до первой приостановки. Он упрощает некоторые тесты collection, но не воспроизводит production ordering.

Все `TestDispatcher` внутри одного теста должны разделять один scheduler:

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

Передавайте dispatchers или dispatcher provider через зависимости вместо жёсткого использования `Dispatchers.IO` и `Dispatchers.Default`. В local tests кода с `Dispatchers.Main` заменяйте Main на `TestDispatcher` и сбрасывайте после теста. Готовое JUnit rule показано в статье [Тестирование ViewModel](viewmodel-testing.md).

Если вызывающей стороне нужно знать о завершении запущенной работы, лучше сделать API приостанавливаемым или вернуть объект завершения. Тест, вынужденный угадывать момент окончания фоновой работы, часто указывает на неясный production API.

### Ошибки и отмена

Проверяйте ошибку как наблюдаемый результат: возвращённое значение, выброшенное исключение или error state. Для контракта с исключением используйте `assertFailsWith`, а не перехватывайте ошибку только ради успешного завершения теста.

Для кода, чувствительного к cancellation, отмените job и проверьте нужную очистку либо отсутствие последующего результата. Тестируемый код должен поддерживать cooperative cancellation; CPU-intensive циклам нужны suspension points или явные проверки вроде `ensureActive()`.

### Детерминированные проверки иерархии Job

Эти JUnit 4 тесты проверяют иерархии из статьи [Coroutine Scopes & Cancellation](../coroutines-flow/scopes-cancellation.md). В тестовых зависимостях нужны одинаковые версии `kotlinx-coroutines-core` и `kotlinx-coroutines-test`, а также JUnit 4.13.2. В этом репозитории документации нет Kotlin-сборки и закреплённой версии корутин; примеры рассчитаны на API kotlinx.coroutines 1.10.2.

Все dispatchers используют `testScheduler`; `runCurrent()` запускает детей до проверок или сигнала сбоя. `awaitCancellation()` удерживает задачу активной без реальных задержек. Независимые job и задачи отменяются с ожиданием завершения в `finally`, даже при падении проверки.

Намеренно падающий `launch` с независимым supervisor передаёт исключение своему handler. Непосредственный ребёнок `supervisorScope` тоже получает явный handler, а тесты проверяют зарегистрированное исключение. В случае `withContext` scoped-вызов передаёт ожидаемое исключение в `try/catch`. Эти handlers фиксируют сбой, а не восстанавливают упавшие корутины. Не устанавливайте `CoroutineExceptionHandler` на сам `TestScope`, чтобы скрыть ошибки. Неожиданные исключения должны приводить к падению теста. См. [документацию тестового модуля](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-test/README.md).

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

Для `StateFlow`, `SharedFlow` и других долгоживущих потоков используйте Turbine или запускайте collector, который тест затем отменяет. Turbine делает подписку, проверки и завершение явными:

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

Если ручной collection должен работать весь тест, запустите его в `backgroundScope`. `runTest` отменит этот scope в конце и не позволит бесконечному collector заблокировать завершение:

```kotlin
val values = mutableListOf<Int>()
backgroundScope.launch(UnconfinedTestDispatcher(testScheduler)) {
    repository.scores.toList(values)
}
```

Для `StateFlow`, созданного через `stateIn(WhileSubscribed(...))`, сохраняйте активный collector во время проверки `.value`, иначе upstream может не запуститься.

### Операторы, зависящие от времени

Проверяйте `debounce`, `timeout`, задержки retry и похожие операторы через виртуальное время, а не реальное ожидание:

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

Оператор и тест должны использовать dispatchers на одном scheduler. Если production-код переключается на реальный dispatcher, виртуальное время не сможет управлять этой частью.

## Отказ от ожидания реального времени

Не используйте `Thread.sleep()` и произвольные задержки для ожидания «на всякий случай». Они замедляют набор и делают результат зависимым от нагрузки CPU и скорости CI. Coroutine tests должны использовать виртуальное время или сигналы завершения. UI tests должны опираться на idling resources Espresso, синхронизацию Compose, `mainClock` или APIs ожидания условий.

## Связанные темы { data-search-exclude }

- [Стратегия тестирования](strategy.md)
- [Тестирование ViewModel](viewmodel-testing.md)
- [Основы Flow](../coroutines-flow/flow-basics.md)
- [StateFlow и SharedFlow](../coroutines-flow/stateflow-sharedflow.md)
- [Coroutine scopes и cancellation](../coroutines-flow/scopes-cancellation.md)
