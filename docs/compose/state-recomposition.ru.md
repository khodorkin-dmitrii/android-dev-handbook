# State & Recomposition

State и recomposition - основа mental model Compose: UI описывается как функция от состояния, а Compose обновляет затронутые части при изменении state. Моделирование screen-level state подробнее разобрано в [UI State Architecture](../architecture/ui-state.md).

## State

### Что такое state в Compose?

State - это любое значение, которое может изменяться со временем и влияет на то, что должен показывать UI.

Примеры UI state:

* текст, введённый в text field;
* выбранная вкладка;
* раскрытый или закрытый dropdown;
* флаг загрузки;
* загруженный контент;
* сообщение об ошибке;
* UI-флаг, связанный со scroll.

В Compose UI обычно описывается как функция от state:

```kotlin
UI = f(state)
```

Когда state меняется, Compose может снова вызвать затронутые composable-функции с новыми значениями и обновить UI.

Важно различать обычные Kotlin-значения и observable state. Изменение обычной переменной само по себе не сообщает Compose, что UI нужно обновить:

```kotlin
var count = 0 // not observable by Compose
```

Compose нужен state, который он может наблюдать: например `State<T>`, `MutableState<T>`, созданный через `mutableStateOf`, или внешний observable state, собранный в Compose state:

```kotlin
var count by remember { mutableStateOf(0) }
```

Compose отслеживает, где observable state был прочитан. Когда этот state меняется, Compose помечает места чтения как требующие обновления и может рекомпозировать затронутый UI.

**Коротко:** state - это данные, которые влияют на то, что показывает UI; Compose может автоматически обновлять UI только тогда, когда эти данные доступны как observable state.

### Observable state и `mutableStateOf`

`mutableStateOf` создаёт наблюдаемый Compose `State`. Изменение, которое считается отличающимся согласно mutation policy, инвалидирует наблюдаемые чтения. Чтение во время composition может запланировать recomposition, а чтение во время layout или drawing - обновление соответствующей фазы.

Обычно `mutableStateOf` используют вместе с `remember`:

```kotlin
var text by remember { mutableStateOf("") }
```

Без `remember` state будет создаваться заново при каждой recomposition.

Для screen-level state чаще лучше использовать `ViewModel` + [`StateFlow`](../coroutines-flow/stateflow-sharedflow.md) и [`collectAsStateWithLifecycle()`](../coroutines-flow/lifecycle-aware-collection.md), а `mutableStateOf` оставлять для локального UI state или state holders, которые осознанно используют Compose runtime.

**Важно:** если хранить mutable collection внутри `mutableStateOf` и менять её содержимое без присваивания нового `value`, Compose может не увидеть изменение.

Предпочитай immutable-обновления UI state:

```kotlin
var items by remember { mutableStateOf<List<String>>(emptyList()) }

items = items + "New item"
```

Если локальная mutable collection state действительно нужна, используй snapshot-aware коллекции Compose, например `mutableStateListOf`. Для screen state из `ViewModel` лучше выбирать immutable models и immutable collections или read-only lists с контролируемым владением.

**Коротко:** `mutableStateOf` - это observable state Compose; при изменении Compose помечает места чтения как требующие обновления, но владелец state всё равно важен.

### Стабильная лямбда не делает `StateFlow.value` наблюдаемым

Вызов `{ stateFlow.value }` во время composition только возвращает текущее значение потока. Он не запускает collection и не регистрирует чтение snapshot state Compose. Стабильность и мемоизация лямбды, а также identity или выведенная компилятором стабильность объекта `StateFlow` этого не меняют. `StateFlow` уведомляет **коллекторы**, а не произвольных читателей `value`; см. [контракт StateFlow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/).

Этот пример намеренно обновляет только поток, не меняя другое Compose state:

<details markdown="1">
<summary>Импорты</summary>

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.update
```

</details>

```kotlin
@Composable
fun BrokenFlowCounter() {
    val count = remember { MutableStateFlow(0) }
    Column {
        CounterLabel(readCount = { count.value })
        Button(onClick = { count.update { it + 1 } }) {
            Text("Increment")
        }
    }
}

@Composable
fun CounterLabel(readCount: () -> Int) {
    Text("Count: ${readCount()}")
}
```

После клика значение потока меняется, но это обновление не инвалидирует `CounterLabel`. Обработка нажатия и ripple внутри кнопки не создают подписку для этой надписи. При посторонней рекомпозиции, которая действительно выполнит код надписи, новое значение может появиться. Поэтому проблема в **отсутствии гарантированного обновления**, а не в том, что UI никогда не изменится. Skipping также может пропустить надпись при рекомпозиции родителя. Создание новой лямбды или добавление `remember` не создаёт подписку.

В Android собирайте поток на уровне route/container и передавайте значение UI-компоненту:

<details markdown="1">
<summary>Импорты</summary>

```kotlin
import androidx.compose.runtime.getValue
import androidx.lifecycle.compose.collectAsStateWithLifecycle
```

</details>

```kotlin
@Composable
fun FlowCounterRoute() {
    val count = remember { MutableStateFlow(0) }
    val value by count.collectAsStateWithLifecycle()
    CounterContent(count = value, onIncrement = { count.update { it + 1 } })
}

@Composable
fun CounterContent(count: Int, onIncrement: () -> Unit) {
    Column {
        Text("Count: $count")
        Button(onClick = onIncrement) { Text("Increment") }
    }
}
```

Исправленный пример также использует UI/runtime imports из первого примера. Локальный поток в `remember` делает демонстрацию самостоятельной; в приложении состояние экрана может поступать из `ViewModel`. Collection записывает полученные значения в Compose `State`, чтение которого через `by` отслеживается во время composition. По умолчанию collection активен при `STARTED` и выше. Зависимость, imports и рекомендации по платформам приведены в [Lifecycle-aware Collection](../coroutines-flow/lifecycle-aware-collection.md).

### Лямбда, читающая Compose `State`

Передача лямбды сама по себе не мешает наблюдению. Используем тот же `CounterLabel`, но с Compose state holder:

<details markdown="1">
<summary>Импорты</summary>

```kotlin
import androidx.compose.runtime.mutableStateOf
```

</details>

```kotlin
@Composable
fun ComposeStateCounter() {
    val count = remember { mutableStateOf(0) }
    val readCount = remember(count) { { count.value } }
    Column {
        CounterLabel(readCount = readCount)
        Button(onClick = { count.value += 1 }) { Text("Increment") }
    }
}
```

Экземпляр `readCount` сохраняется, но его вызов во время composition `CounterLabel` читает Compose `State.value`. Snapshot-система регистрирует чтение в активном restart scope; значимое изменение state инвалидирует этот scope даже при неизменном параметре-лямбде. Сравнивайте `{ stateFlow.value }`, где такого snapshot-чтения нет, и `{ composeState.value }`.

Важно, где лямбда **вызывается**. Чтение в layout/draw может инвалидировать соответствующую фазу без рекомпозиции. Чтение только в обработчике клика не создаёт подписку композиции. При этом запись из обработчика может инвалидировать уже существующих наблюдателей. См. [фазы Compose](https://developer.android.com/develop/ui/compose/phases) и пример отложенного чтения в [Compose Performance](performance.md).

### Что такое recomposition?

Recomposition - это повторный вызов composable-функций, когда изменился state, прочитанный во время Composition. Compose старается обновлять только затронутую часть UI tree и пропускать неизменившиеся composable.

Recomposition сама по себе нормальна и не является багом. Проблема появляется, когда она слишком частая, затрагивает слишком большую часть UI или внутри composable выполняется дорогая работа. Performance-сценарии подробнее разобраны в [Compose Performance](performance.md).

Важно различать фазы Compose: Composition определяет, что показывать, Layout измеряет и размещает, Drawing рисует. State change может перезапустить одну или несколько фаз в зависимости от того, где state читается: в body composable, layout modifier или draw phase.

Например, state, прочитанный прямо в body composable, может вызвать recomposition. State, прочитанный только внутри draw modifier, может не запускать recomposition и перезапустить только drawing.

**Коротко:** recomposition - это механизм, через который Compose обновляет UI при изменении state; цель не в том, чтобы полностью её избегать, а в том, чтобы держать её узкой и дешёвой.

### `remember` vs `rememberSaveable`

`remember` сохраняет значение между recomposition в пределах текущей composition. Он не переживает удаление composable из composition, configuration change или process death.

`rememberSaveable` тоже сохраняет значение между recomposition, но дополнительно пытается восстановить его после `Activity` / `Fragment` recreation через saved instance state, если тип можно сохранить в `Bundle` или для него задан `Saver`.

`remember` подходит для локального transient UI state и кэширования вычислений внутри composition. `rememberSaveable` подходит для простого UI state, который пользователь ожидает восстановить после rotation: например input text, selected tab или selected item id.

Не храни в `rememberSaveable` большие списки, bitmaps или полные screen data. Он опирается на saved instance state и должен использоваться только для небольшого UI element state.

**Важно:** ни `remember`, ни `rememberSaveable` не заменяют `ViewModel` или persistent storage. Для screen/business state лучше использовать `ViewModel`, `SavedStateHandle`, repository/cache/database в зависимости от данных.

**Коротко:** `remember` переживает recomposition, а `rememberSaveable` дополнительно переживает recreation, если значение можно сохранить.

### `remember` и устаревшие захваты

`remember { ... }` выполняет вычисление один раз за время присутствия этого call site в composition, если ключи не меняются. Он может сохранить первоначальное извлечённое значение или callback. Внутри composable эти варианты чтения ведут себя по-разному:

```kotlin
val composeState = remember { mutableStateOf(0) }
val extracted = composeState.value

val staleReader = remember { { extracted } }
val keyedReader = remember(extracted) { { extracted } }
val liveReader = remember(composeState) { { composeState.value } }
```

`staleReader` сохраняет первоначальный `Int`. `keyedReader` заменяется, когда при рекомпозиции меняется `extracted`. `liveReader` сохраняет **объект** state и читает актуальное значение при вызове; наблюдаемость чтения зависит от фазы вызова. Это варианты для сравнения, а не три подписки, которые нужно оставлять в приложении.

Аналогично `remember { { onSave() } }` может сохранить первый параметр `onSave`. Передавайте `onSave` напрямую, если обёртка не нужна, либо используйте `remember(onSave)`, когда явное кэширование обёртки оправдано. Для долгоживущего эффекта/callback, которому нужно актуальное значение без перезапуска эффекта, см. [`rememberUpdatedState`](side-effects.md). Он хранит последнее значение, переданное композицией, но не собирает поток и не заменяет `collectAsStateWithLifecycle()`.

### Где должен жить state?

State должен жить в самом низком месте, которое владеет им и может корректно его обновлять.

Частые уровни ownership:

* локальный state UI-элемента: `remember`;
* локальный UI state, который должен пережить recreation: `rememberSaveable`;
* screen state или state, связанный с business logic: `ViewModel`;
* state, который должен пережить process death или app restart: `SavedStateHandle`, repository, database, DataStore или backend.

Например, информация о том, раскрыт ли dropdown, обычно может оставаться внутри composable. Загруженный профиль пользователя, payment state или состояние отправки формы обычно принадлежат `ViewModel`.

Полезное правило: если state влияет только на один небольшой UI-элемент и не нужен другим слоям, держи его локально. Если state описывает экран, business logic или загрузку данных, перенеси его в screen-level state holder и моделируй как часть [UI state](../architecture/ui-state.md).

**Коротко:** держи state настолько локально, насколько возможно, но настолько высоко, насколько необходимо.

### State hoisting

State hoisting - это вынос state из child composable к ближайшему common owner, чтобы composable стал более stateless, переиспользуемым и тестируемым.

Обычно child получает `value` и callback вроде `onValueChange`, а state хранится выше: в parent composable, screen state holder или `ViewModel`, если state относится к экрану или business logic. One-off actions вроде navigation или snackbar лучше отделять от durable state и обычно обрабатывать через [Compose side effects](side-effects.md).

Stateless composable отдаёт наружу value и events:

```kotlin
@Composable
fun SearchField(
    query: String,
    onQueryChange: (String) -> Unit
) {
    TextField(
        value = query,
        onValueChange = onQueryChange
    )
}
```

Owner хранит и обновляет state:

```kotlin
@Composable
fun SearchScreen() {
    var query by rememberSaveable { mutableStateOf("") }

    SearchField(
        query = query,
        onQueryChange = { query = it }
    )
}
```

Не всё состояние нужно hoist-ить до `ViewModel`. Локальный UI state, например `expanded` у dropdown или pressed/animation state, может оставаться внутри composable, если он не нужен другим слоям и не должен переживать screen recreation.

**Коротко:** state hoisting отделяет владение state от UI rendering; UI получает state и отправляет events, а owner решает, как state меняется.

## Stability и оптимизация

### Стабильность, мемоизация и наблюдение

| Механизм | За что отвечает | Чего не обеспечивает |
|---|---|---|
| Стабильность параметра и skipping | Сравнение параметров и возможность пропустить подходящий composable-вызов без собственной инвалидации | Наблюдение за произвольными mutable-полями или результатом лямбды |
| Мемоизация лямбды | Повторное использование экземпляра при неизменных ключах захвата | Подписку на источник, который читает лямбда |
| Отслеживание чтений Compose `State` | Инвалидацию наблюдающего restart scope либо фазы layout/draw | Неизменяемость захваченных объектов |

Compose Compiler считает function types стабильными, включая лямбды с нестабильными захватами. Это не обещает неизменяемость захваченных данных или наблюдаемость результата. Стабильные параметры могут меняться между вызовами, а инвалидированный чтением state scope может выполняться с неизменными параметрами. Правила сравнения ключей захвата и условия по версиям см. в разделе [Strong Skipping](performance.md#strong-skipping-and-captured-values).

### Stable parameters / `@Stable` / immutability

Stability в Compose помогает compiler/runtime понять, можно ли безопасно пропустить recomposition, если параметры composable не изменились.

Стабильный тип имеет предсказуемый `equals()` / identity contract и сообщает Compose об изменениях так, чтобы UI мог быть обновлён корректно. Immutable data classes с `val` properties и immutable collections или read-only данными с контролируемым владением обычно проще для Compose, чем mutable objects с неявными изменениями.

`data class` не становится глубоко immutable автоматически, если внутри есть mutable collections или mutable objects:

```kotlin
data class UiState(
    val items: MutableList<String>
)
```

Хотя `items` объявлен как `val`, содержимое списка всё равно может меняться. Compose может не отследить такие внутренние мутации корректно. Лучше использовать state models, которые наружу отдают immutable collections или read-only lists с контролируемым владением:

```kotlin
data class UiState(
    val items: List<String>
)
```

`@Stable` и `@Immutable` - это contracts с Compose compiler, а не магическая оптимизация. Нельзя помечать mutable model как stable, если изменения её полей не отслеживаются Compose: UI может перестать обновляться корректно.

Сначала предпочитай настоящую immutability. Stability annotations используй только тогда, когда понимаешь contract и можешь его гарантировать.

**Коротко:** stable parameters позволяют Compose безопаснее пропускать recomposition, но annotations должны отражать реальное поведение state; неправильная stability - это correctness bug, а не просто проблема performance.

### Как уменьшать лишние recomposition?

Лишние recomposition уменьшают не запретом recomposition как таковой, а правильным размещением state и снижением стоимости affected UI.

Практические приёмы:

* держать state ближе к месту использования;
* hoist-ить только shared state;
* дробить экран на разумные composable;
* использовать stable keys в lazy lists;
* избегать тяжёлой работы в composable body;
* не создавать новые unstable objects без необходимости;
* предпочитать immutable UI models;
* читать часто меняющийся state как можно ниже в UI tree.

`remember` полезен для кэширования вычислений внутри composition, но не должен скрывать business logic.

`derivedStateOf` полезен, когда input state меняется часто, а derived result меняется реже и UI должен инвалидироваться только при изменении результата. Это один из распространённых инструментов для снижения лишней работы, описанных в [Compose Performance](performance.md).

Например, scroll position списка может меняться очень часто, но UI может интересовать только то, виден ли первый item:

```kotlin
val showScrollToTop by remember(listState) {
    derivedStateOf {
        listState.firstVisibleItemIndex > 0
    }
}
```

Ключ заменяет derived state, если передан другой `listState`; обычные обновления прокрутки наблюдаются через чтение того же объекта state внутри `derivedStateOf`.

Не используй `derivedStateOf` для каждого computed value. Он добавляет сложность и наиболее полезен тогда, когда предотвращает лишнюю invalidation из-за часто меняющегося input state.

**Коротко:** оптимизируй recomposition через понимание, какой state где читается, затем уменьшай лишнюю invalidation и дорогую работу вместо того, чтобы вслепую добавлять `remember` везде.

## Связанные темы { data-search-exclude }

- [Compose Performance](performance.md)
- [Side Effects](side-effects.md)
- [Lifecycle-aware Collection](../coroutines-flow/lifecycle-aware-collection.md)
- [Compose Testing](testing.md)
