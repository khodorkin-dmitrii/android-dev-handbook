# Coroutine Scopes & Cancellation

Coroutine scope задаёт lifetime асинхронной работы. Cancellation останавливает эту работу, когда её owner больше не активен или когда новая операция заменяет старую.

В Android главный вопрос не только “как запустить coroutine?”, а “кто владеет этой работой и когда она должна остановиться?”.

## Выбирайте scope по владельцу

Coroutine должна запускаться в scope, который совпадает с lifetime работы:

- `viewModelScope` - состояние экрана и user actions, которыми владеет `ViewModel`;
- `lifecycleScope` - работа, которой владеет `Activity` или `Fragment`;
- `repeatOnLifecycle` / lifecycle-aware collection - UI collection, которая должна стартовать и останавливаться вместе с lifecycle state;
- `coroutineScope` / `supervisorScope` - дочерние задачи текущей suspend-операции; оба ждут завершения блока и его детей;
- явно управляемый application/external scope - работа, принадлежащая компоненту с более долгим временем жизни;
- `WorkManager` - отложенная работа, для которой нужно сохранять планирование за пределами жизни текущего процесса.

Не выбирайте scope только потому, что к нему легко обратиться. Lifetime определяет owner.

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

Здесь работа принадлежит `ViewModel`. Когда `ViewModel` будет очищена, запущенная coroutine отменится.

## Structured concurrency

Structured concurrency связывает дочерние корутины с родительской операцией. Родитель ждёт завершения своих структурированных детей, отмена распространяется вниз, а распространение сбоев определяется иерархией job.

Это не даёт async work “утекать” за пределы владельца. Если screen, request или use case завершён, связанная child work тоже должна завершиться или отмениться.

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

В `coroutineScope` сбой ребёнка с исключением, отличным от `CancellationException`, отменяет остальных детей, а ошибка передаётся выше. Для all-or-nothing работы это обычно правильное поведение.

`GlobalScope` в Android обычно считается smell: у coroutine нет понятного owner, её сложнее отменять, тестировать и анализировать.

## `Job` и cancellation hierarchy

`Job` представляет cancellable coroutine work. Scope содержит `Job`, а child coroutines образуют под ним иерархию.

Когда parent `Job` отменяется, его children тоже отменяются.

```kotlin
val job = viewModelScope.launch {
    repository.sync()
}

job.cancel()
```

Ручное хранение `Job` полезно, когда новое user action заменяет старую операцию:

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

Для поиска на Flow такое поведение часто чище выражается через `flatMapLatest`.

### Передача `Job` в `launch`

У элементов контекста уникальные ключи. В `scope.launch(Job())` переданный `Job` заменяет унаследованный родительский `Job`; затем builder создаёт собственный `Job` корутины как ребёнка переданного job. Новый `Job()` или `SupervisorJob()` без родителя не связан с исходным scope.

```text
scope Job                         independent Job() / SupervisorJob()
  (no link to the new launch)        +-- launch Job (ordinary)
                                          +-- child A
                                          +-- child B
```

Такой код ошибочен, если работа должна прекращаться вместе с экраном:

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

Для работы, принадлежащей экрану, сохраните унаследованного родителя:

```kotlin
val task = viewModelScope.launch {
    repository.refresh()
}
// Clearing the ViewModel cancels task and its structured children.
```

Явно переданный job не обязательно приводит к утечке памяти. Риск в том, что работа продолжится дольше необходимого и будет удерживать ресурсы или ссылки на экран. Конечная задача может завершиться сама. `Job(parentJob)` сохраняет отмену сверху от указанного родителя, но добавляет job с ручным управлением: после завершения детей он не завершается автоматически, его владелец должен вызвать `complete()` или `cancel()`. Для обычных дочерних задач предпочтительнее унаследованный job. См. [контракт Job](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-job/).

`launch(SupervisorJob())` тоже создаёт обычный job для `launch`. Сбой child A отменит эту launch-корутину и child B. Изолированы только **непосредственные** дети supervisor, а не его внуки на схеме. Независимый supervisor переживёт сбой `launch` и требует явного завершения. Дополнительный job корутины виден в [реализации builders](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-core/common/src/Builders.common.kt).

## `coroutineScope` vs `supervisorScope`

Используйте `coroutineScope`, когда дочерние задачи относятся к одной all-or-nothing операции. Сбой одного ребёнка, не связанный с отменой, отменяет остальных.

Используйте `supervisorScope`, когда child tasks независимы и допустим partial success.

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

Здесь операция принадлежит вызывающей корутине и ждёт оба запроса. Только ожидаемый `IOException` превращается в резервное значение; отмена распространяется дальше. Обычный `runCatching` перехватывает и `CancellationException`, поэтому нельзя незаметно превращать отмену в успешный результат.

Supervision изолирует распространение сбоев, а не поглощает исключения. Сбой одного непосредственного ребёнка с исключением, отличным от `CancellationException`, не отменяет supervisor и остальных его детей. Обычная отмена ребёнка не приводит к сбою родителя и при обычном `Job`. Отмена родителя по-прежнему отменяет его потомков. См. [контракт SupervisorJob](https://github.com/Kotlin/kotlinx.coroutines/blob/1.10.2/kotlinx-coroutines-core/common/src/Supervisor.kt).

Android `viewModelScope` по умолчанию использует supervision. Сбои его непосредственных детей изолированы друг от друга, но для необработанных исключений всё равно нужна политика обработки: они могут привести к падению приложения.

### Почему `withContext(SupervisorJob())` ведёт себя иначе

`withContext` создаёт scoped-корутину с обычным распространением сбоев детей. Замена её родительского job не превращает саму корутину в supervisor:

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

В первом случае сбой child A отменяет корутину `withContext` и child B. Вызов ждёт очистки, затем выбрасывает исключение вызывающему коду; независимый supervisor его не обрабатывает. Отмена вызывающей корутины не достигает этого блока через иерархию job. При смене dispatcher отмена дополнительно может проявиться при возврате к вызывающему коду. Замена job не является поддерживаемым подходом для нового кода; см. [withContext](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/with-context.html).

Вместо этого задайте структурированную границу supervision:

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

Операцией владеет вызывающая корутина. Первый ребёнок обрабатывает ожидаемую I/O-ошибку, второй продолжает работу. Для неожиданных исключений в `launch` нужна отдельная политика обработки. Отмена вызывающей корутины отменяет supervisor и обоих детей. Исключение в самом блоке `supervisorScope` отменяет его детей и передаётся вызывающему коду. Например, к этому приводит неперехваченное исключение из `await()` внутри блока. Обе scoped-функции ждут завершения детей, включая очистку при отмене, до возврата. См. [supervisorScope](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/supervisor-scope.html).

### `launch`, `async` и ответственность за исключения

- `launch` не возвращает результат, содержащий исключение. При обычном родителе сбой распространяется вверх. У корневой корутины или непосредственного ребёнка supervisor необработанное исключение попадает в `CoroutineExceptionHandler` либо в платформенный механизм необработанных исключений. `join()` только ждёт и не выбрасывает исключение завершившейся задачи.
- `async` сохраняет исключение в `Deferred`; `await()` выбрасывает его. При обычном родителе сбой также немедленно отменяет родителя, ещё до `await()`. Перехват только вокруг `await()` не отменяет уже произошедшую отмену. При supervising parent ожидаемые ошибки обрабатывают на `await()` либо внутри ребёнка.
- `CoroutineExceptionHandler` получает иначе необработанные исключения уже завершившихся корутин. Он не может возобновить упавшую корутину или восстановить отменённых siblings. Он не заменяет `try/catch`, не обрабатывает результаты `async`, а handler на обычном ребёнке не останавливает распространение сбоя к родителю.

Обрабатывайте ошибки, после которых можно продолжать работу, внутри задачи либо вокруг scoped suspend-вызова. Для итогового сообщения об ошибке устанавливайте handler на подходящей границе корневого или supervised `launch`. Обычный `CancellationException` не передаётся как необработанный сбой. См. [обработку исключений](https://kotlinlang.org/docs/exception-handling.html) и [контракт handler](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-exception-handler/).

### Работа, которая переживает текущий вызов

Выберите явного владельца вместо добавления `Job()` в builder. Например, передайте scope, которым управляет компонент приложения или владелец сессии:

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

Компонент хранит `RefreshOwner`, вызывает `close()` в конце своего времени жизни и задаёт политику сообщения об ошибках. Возвращённый job позволяет отдельно отменить задачу или дождаться её через `join()`. Текущий вызывающий код этой задачей не владеет: его отмена не отменяет внешнюю задачу. Используйте `coroutineScope` / `supervisorScope`, если операция должна владеть детьми и ждать их. Scope приложения живёт только в текущем процессе и не гарантирует завершения после его уничтожения; для сохраняемого планирования используйте [WorkManager](../android/background-work-system-behavior.md). `GlobalScope` не является стандартным исправлением. См. [рекомендации Android по корутинам](https://developer.android.com/kotlin/coroutines/coroutines-best-practices).

## `viewModelScope`

`viewModelScope` привязан к `ViewModel` и отменяется при вызове `onCleared()`.

Используйте его для screen-level async work:

- загрузка данных экрана;
- обработка user actions;
- обновление `StateFlow` и `SharedFlow`;
- вызовы repositories или use cases;
- координация UI state.

`viewModelScope` не переживает process death и не предназначен для гарантированной background execution. Для надёжной deferrable work, которая должна продолжаться вне UI lifetime, используйте `WorkManager`.

`viewModelScope` по умолчанию использует main dispatcher. Тяжёлую CPU или I/O работу лучше переносить в repository/use case и там осознанно переключать dispatcher:

```kotlin
suspend fun parseLargeFile(file: File): ParsedData =
    withContext(Dispatchers.Default) {
        parser.parse(file)
    }
```

## Cooperative cancellation

Coroutine cancellation кооперативная. Coroutine не “убивается” мгновенно на произвольной инструкции. Она должна дойти до cancellable suspension point или явно проверить cancellation.

Обычно cancellation поддерживают:

- `delay()`;
- `withContext()`;
- Flow collection и operators;
- многие network/database calls, если библиотека это поддерживает;
- `withTimeout()`.

CPU-heavy loops должны проверять cancellation вручную:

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

Типичные ошибки:

- использовать `GlobalScope` для обычной app work;
- ловить `Exception` и проглатывать `CancellationException`;
- запускать долгий CPU loop без `ensureActive()` или suspension points;
- не отменять старую работу, когда новое user action заменяет её;
- показывать cancellation пользователю как ошибку.

## `CancellationException`

`CancellationException` - это нормальный control signal для coroutine cancellation. Не обрабатывайте его как обычную ошибку.

Если вы ловите `Exception`, сначала rethrow `CancellationException`:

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

То же правило работает для Flow:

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

Если проглотить cancellation, можно сломать structured concurrency и удерживать работу дольше, чем нужно.

## Cleanup и timeout

Используйте `try/finally`, когда нужно закрыть ресурсы или сбросить временный UI state после cancellation.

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

Если cleanup сам должен вызвать suspend function после cancellation, оберните только эту маленькую cleanup-часть в `NonCancellable`:

```kotlin
try {
    uploadFile()
} finally {
    withContext(NonCancellable) {
        repository.markUploadFinished()
    }
}
```

Используйте `NonCancellable` осторожно. Он задерживает cancellation и не должен оставлять обычную business work жить после отмены owner.

Используйте `withTimeout()` или `withTimeoutOrNull()`, чтобы ограничить время выполнения:

```kotlin
val config = withTimeoutOrNull(10_000) {
    repository.fetchRemoteConfig()
}
```

`withTimeout()` бросает `TimeoutCancellationException`, subtype `CancellationException`. Timeout нужно сочетать с понятным error mapping и аккуратной retry policy. Не retry-те вслепую validation errors, payments или операции, которые могут создать duplicate effects.

Проверяйте и успех до deadline, и отмену при его превышении: дождитесь очистки в `finally` и убедитесь, что поздний результат не публикуется. На test dispatcher deadline операции использует виртуальное время; отдельный timeout `runTest` ограничивает реальную длительность теста. См. [тесты timeout и отмены](../testing/coroutines-flow-testing.md#timeout-cancellation).

## Практические Android-правила

- Выбирайте scope по lifetime владельца работы.
- Используйте `viewModelScope` для screen work, которой владеет `ViewModel`.
- Используйте lifecycle-aware APIs для UI collection.
- Используйте `WorkManager` для надёжной deferrable background work.
- Используйте `coroutineScope` для all-or-nothing parallel work.
- Используйте `supervisorScope` для независимых child tasks с partial success.
- Избегайте `GlobalScope` в обычном app code.
- Rethrow `CancellationException`.
- Добавляйте cancellation checks в CPU-heavy loops.
- Делайте cleanup маленьким и явным.

## Связанные темы { data-search-exclude }

- [Coroutines Basics](basics.md)
- [Flow Basics](flow-basics.md)
- [Channels](channels.md)
- [Lifecycle-aware Collection](lifecycle-aware-collection.md)
- [Тестирование Coroutines и Flow](../testing/coroutines-flow-testing.md)
- [UI State Architecture](../architecture/ui-state.md)
