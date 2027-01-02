# MAR-12. Алгоритмические схемы вызовов MCP

Схемы дополняют [описание алгоритмов](mcp-request-processing.md). У каждого типа операции своя схема. Для карточек она применяется к персонажам, локациям и событиям. Для операций с документами, утверждениями, ссылками и основаниями схемы показывают предложенный контракт из §5. [MAR-12](https://linear.app/marzipan-coin/issue/MAR-12/opisat-algoritmy-obrabotki-zaprosov-mcp-v-lorekeepermcp)

- [Общая обработка](#общая-обработка)
- [Карточки](#карточки)
- [Направленные связи](#направленные-связи)
- [Документы](#документы)
- [Утверждения](#утверждения)
- [Ссылки и основание истины](#ссылки-и-основание-истины)
- [Конфликты записи](#конфликты-записи)

## Общая обработка

### Вход и ответ MCP

```mermaid
flowchart TD
    call(["tools/call"]) --> route{"Корректный вызов известного инструмента?"}
    route -->|Нет| protocol(["Ошибка протокола MCP"])
    route -->|Да| validate["Проверить схему аргументов и запомнить присутствующие поля"]
    validate --> valid{"Аргументы валидны?"}
    valid -->|Нет| invalid(["VALIDATION_ERROR"])
    valid -->|Да| owner{"Сам ввод выражает решение владельца?"}
    owner -->|Да| grant{"Есть явное указание и доверенное полномочие?"}
    grant -->|Нет| forbidden(["FORBIDDEN"])
    grant -->|Да| access
    owner -->|Нет| access{"Тип операции"}
    access -->|Чтение| select["Прочитать и собрать ответ из одного снимка"]
    access -->|Запись| transaction["Выполнить транзакцию записи"]
    select --> result{"Результат операции"}
    transaction --> result
    result -->|Успех| success(["Ответ MCP с данными"])
    result -->|Ошибка| failure(["Ответ MCP с isError и кодом"])
```

При записи `canonStatus: approved` и вызове `set_fact_basis` проверка владельца начинается до чтения цели. Если правка снимает текущее `approved`, проверка зависит от сохранённой карточки и выполняется внутри транзакции.

### Транзакция записи и повтор

```mermaid
flowchart TD
    begin(["BEGIN"]) --> work["Заново прочитать состояние с защитой от конкуренции<br/>Проверить условия и подготовить изменения и ответ"]
    work -->|Условия выполнены| commit["COMMIT"]
    work -->|Отказ или сбой| rollback["Откатить операцию или подтвердить откат SQL"]
    commit --> outcome{"Исход фиксации"}
    outcome -->|Подтверждена| success(["Вернуть результат"])
    outcome -->|Неизвестен| unknown(["WRITE_OUTCOME_UNKNOWN<br/>Сверить состояние перед повтором"])
    outcome -->|Подтверждён откат| rollback
    rollback --> transient{"Временный сбой SQL?"}
    transient -->|Нет| error(["Вернуть код по причине и ограничению SQL"])
    transient -->|Да| retry{"Допустим ещё один повтор?"}
    retry -->|Да| begin
    retry -->|Нет| exhausted(["WRITE_RETRYABLE"])
```

В схемах конкретных записей узел с кодом ошибки после `BEGIN` означает отказ с откатом по общей схеме. Узел `COMMIT` ведёт к успешному ответу только при подтверждённой фиксации. Преобразования ошибок SQL приведены в §2, условия повтора в §6 [описания алгоритмов](mcp-request-processing.md).

## Карточки

### Создание карточки

Инструменты `create_character`, `create_location`, `create_event`.

```mermaid
flowchart TD
    input(["name или title и поля своего типа"]) --> validate{"Имя или заголовок непусты, поля валидны?"}
    validate -->|Нет| invalid(["VALIDATION_ERROR"])
    validate -->|Да| approved{"Запрошен approved?"}
    approved -->|Да| owner{"Решение владельца проверено?"}
    owner -->|Нет| forbidden(["FORBIDDEN"])
    owner -->|Да| defaults
    approved -->|Нет| defaults["Пропуск необязательного поля или null → SQL NULL<br/>Пустой массив → пустой список"]
    defaults --> begin["BEGIN"]
    begin --> insert["Выдать серверный ID<br/>Вставить строку с типом инструмента"]
    insert --> project["Собрать полную проекцию карточки"]
    project --> commit["COMMIT"]
    commit --> result(["Карточка с новым ID"])
```

### Список карточек

Инструменты `list_characters`, `list_locations`, `list_events`.

```mermaid
flowchart TD
    input(["Пустой объект аргументов"]) --> validate{"Аргументы допустимы?"}
    validate -->|Нет| invalid(["VALIDATION_ERROR"])
    validate -->|Да| select["SELECT по типу инструмента<br/>Взять id и name или title"]
    select --> result(["Массив кратких карточек<br/>При отсутствии строк вернуть пустой массив"])
```

### Чтение карточки по ID

Инструменты `get_character`, `get_location`, `get_event`.

```mermaid
flowchart TD
    input(["Проверенный id"]) --> select["SELECT по ID и типу инструмента"]
    select --> found{"Строка найдена?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| project["Собрать поля своего типа<br/>Сохранить различие null и пустых списков"]
    project --> result(["Полная карточка"])
```

### Частичное обновление карточки

Инструменты `update_character`, `update_location`, `update_event`.

```mermaid
flowchart TD
    input(["Проверенные id и переданные поля"]) --> begin["BEGIN"]
    begin --> select["Прочитать актуальную строку по ID и типу<br/>Защитить от конкурентной правки"]
    select --> found{"Строка найдена?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| approval{"Правка снимает или меняет текущее approved?"}
    approval -->|Да| grant{"Есть явное решение и полномочие?"}
    grant -->|Нет| forbidden(["FORBIDDEN"])
    grant -->|Да| patch
    approval -->|Нет| patch{"Переданы изменяемые поля?"}
    patch -->|Нет| project
    patch -->|Да| update["Обновить только переданные поля<br/>null очищает, пустой массив заменяет список"]
    update --> project["Собрать карточку с прежним ID"]
    project --> commit["COMMIT"]
    commit --> result(["Полная карточка"])
```

Возврат текущей карточки для вызова только с `id` показан по предложению §3.

### Удаление карточки

Инструменты `delete_character`, `delete_location`, `delete_event`.

```mermaid
flowchart TD
    input(["Проверенный id"]) --> begin["BEGIN"]
    begin --> select["Найти карточку по ID и типу"]
    select --> found{"Карточка найдена?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| linked{"Есть исходящая или входящая связь?"}
    linked -->|Да| conflict(["ENTITY_HAS_LINKS"])
    linked -->|Нет| cleanup["Очистить принадлежащие карточке факты по предложению §5"]
    cleanup --> remove["Удалить карточку"]
    remove -->|Отказ FK связей| conflict
    remove -->|Строка удалена| commit["COMMIT"]
    commit --> result(["ID удалённой карточки"])
```

## Направленные связи

### Общая проверка при создании и обновлении

```mermaid
flowchart TD
    input(["Итоговые концы, роль и описание внутри транзакции"]) --> pair{"Пара типов разрешена?"}
    pair -->|Нет| unsupported(["UNSUPPORTED_LINK_TYPE"])
    pair -->|Да| ends["Проверить оба конца по ID и указанным типам"]
    ends --> found{"Обе карточки найдены?"}
    found -->|Нет| missing(["NOT_FOUND с указанием конца"])
    found -->|Да| compare["Сравнить полный кортеж, включая описание<br/>При обновлении исключить свой ID"]
    compare --> exists{"Есть точный дубль?"}
    exists -->|Да| duplicate(["DUPLICATE_LINK с existingId, если известен"])
    exists -->|Нет| ready(["Можно записывать с контролем FK и уникальности в SQL"])
```

Два `NULL` в описании считаются равными. Для текста предлагается точное сравнение сохранённых значений. Это правило относится к проверке дублей. Поисковый фильтр роли определяется в MAR-11.

### Создание связи

Инструмент `create_link`.

```mermaid
flowchart TD
    input(["Проверенные типизированные концы, роль и описание"]) --> begin["BEGIN"]
    begin --> prepare["Собрать кортеж в исходном порядке<br/>Пропуск описания или null → SQL NULL"]
    prepare --> validate{"Общая проверка записи пройдена?"}
    validate -->|Нет| invalid(["Отказ с кодом проверки"])
    validate -->|Да| insert["INSERT с серверным ID и проверкой ограничений SQL"]
    insert -->|Конфликт или другой отказ| conflict(["Код по нарушенному ограничению SQL"])
    insert -->|Строка вставлена| commit["COMMIT"]
    commit --> result(["Полная связь с новым ID"])
```

### Чтение связи по ID

Инструмент `get_link`.

```mermaid
flowchart TD
    input(["Проверенный id"]) --> select["SELECT из lore_link по ID"]
    select --> found{"Связь найдена?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| result(["Полная связь с исходным направлением"])
```

### Частичное обновление связи

Инструмент `update_link`.

```mermaid
flowchart TD
    input(["Проверенные id и переданные поля связи"]) --> begin["BEGIN"]
    begin --> lock["Прочитать актуальную связь с защитой от конкуренции"]
    lock --> found{"Связь найдена?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| patch["Собрать итоговые концы, роль и описание<br/>Пропущенное взять из текущей строки"]
    patch --> validate{"Общая проверка итоговой записи пройдена?"}
    validate -->|Нет| invalid(["Отказ с кодом проверки"])
    validate -->|Да| update["Записать изменения с контролем ограничений SQL<br/>При изменении содержания повысить ревизию связи по предложению §5"]
    update -->|Конфликт или другой отказ| conflict(["Код по нарушенному ограничению SQL"])
    update -->|Проверки SQL пройдены| commit["COMMIT"]
    commit --> result(["Полная связь с прежним ID"])
```

### Удаление связи

Инструмент `delete_link`.

```mermaid
flowchart TD
    input(["Проверенный id"]) --> begin["BEGIN"]
    begin --> lock["Прочитать и защитить связь"]
    lock --> found{"Связь найдена?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| cleanup["Очистить принадлежащие связи факты по предложению §5"]
    cleanup --> remove["Удалить строку lore_link"]
    remove --> commit["COMMIT"]
    commit --> result(["ID удалённой связи<br/>Карточки обоих концов доступны"])
```

### Поиск прямых связей

Инструмент `search_links`. Проверка карточки и поиск читают один снимок SQL.

```mermaid
flowchart TD
    input(["Проверенные entityId, relatedType и необязательная role"]) --> select["Прочитать карточку по entityId"]
    select --> found{"Карточка существует?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| both["Выполнить обе ветви поиска"]
    both --> outgoing["Выбрать строки, где карточка — источник<br/>Тип цели равен relatedType"]
    both --> incoming["Выбрать строки, где карточка — цель<br/>Тип источника равен relatedType"]
    outgoing --> union["Объединить по ID связи<br/>Самоссылку оставить один раз"]
    incoming --> union
    union --> filter{"Передана role?"}
    filter -->|Да| match["Применить будущее правило MAR-11"]
    filter -->|Нет| result
    match --> result(["Массив связей с сохранённым направлением<br/>При отсутствии совпадений вернуть пустой массив"])
```

## Документы

Вызовы в этом и двух следующих разделах относятся к предложенному контракту §5 [описания алгоритмов](mcp-request-processing.md).

### Регистрация документа

Инструмент `create_document`.

```mermaid
flowchart TD
    input(["title и необязательный reference"]) --> valid{"Название непустое и типы допустимы?"}
    valid -->|Нет| invalid(["VALIDATION_ERROR"])
    valid -->|Да| begin["BEGIN"]
    begin --> insert["Вставить библиографическую запись с новым ID"]
    insert --> commit["COMMIT"]
    commit --> result(["Зарегистрированный документ"])
```

### Чтение документа по ID

Инструмент `get_document`.

```mermaid
flowchart TD
    input(["Проверенный id"]) --> select["SELECT из lore_document по ID"]
    select --> found{"Документ найден?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| result(["Документ"])
```

### Список документов

Инструмент `list_documents`.

```mermaid
flowchart TD
    input(["Пустой объект аргументов"]) --> valid{"Аргументы допустимы?"}
    valid -->|Нет| invalid(["VALIDATION_ERROR"])
    valid -->|Да| select["Прочитать записи lore_document"]
    select --> result(["Массив документов<br/>При отсутствии строк вернуть пустой массив"])
```

## Утверждения

### Создание утверждения

Инструмент `create_fact`.

```mermaid
flowchart TD
    input(["Проверенные subject, statement и необязательный field"]) --> begin["BEGIN"]
    begin --> lock["Найти и защитить субъект указанного вида"]
    lock --> found{"Субъект найден?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| field{"Передана привязка к полю?"}
    field -->|Да| valid{"Поле разрешено, свободно и его значение совпадает?"}
    valid -->|Нет| invalid(["VALIDATION_ERROR"])
    valid -->|Да| snapshot["Сохранить снимок скалярного поля"]
    field -->|Нет| link{"Субъект — связь?"}
    link -->|Да| revision["Запомнить её content_revision"]
    link -->|Нет| insert
    snapshot --> insert["Вставить утверждение с серверным ID и revision 1"]
    revision --> insert
    insert --> commit["COMMIT"]
    commit --> result(["Утверждение с пустым списком ссылок,<br/>basis = null и вычисленным matchesCurrent"])
```

### Чтение утверждения по ID

Инструмент `get_fact`.

```mermaid
flowchart TD
    input(["Проверенный id"]) --> select["Найти утверждение в согласованном снимке SQL"]
    select --> found{"Утверждение найдено?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| read["Получить формулировку, ревизию, ссылки и основание"]
    read --> current["Вычислить matchesCurrent по субъекту в том же снимке"]
    current --> result(["Утверждение с результатом проверки привязки"])
```

### Список утверждений по субъекту

Инструмент `list_facts`.

```mermaid
flowchart TD
    input(["Проверенный subject с kind и id"]) --> select["Найти субъект в согласованном снимке SQL"]
    select --> found{"Субъект найден?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| read["Прочитать утверждения субъекта, ссылки и основания"]
    read --> current["Вычислить matchesCurrent каждого утверждения в том же снимке"]
    current --> result(["Массив утверждений<br/>При отсутствии записей вернуть пустой массив"])
```

### Вычисление актуальности привязки

```mermaid
flowchart TD
    input(["Сохранённое утверждение и состояние субъекта из одного снимка"]) --> binding{"Вид привязки"}
    binding -->|Поле карточки| field["Сравнить значение поля с сохранённым снимком"]
    binding -->|Связь| link["Сравнить текущую ревизию связи с сохранённой"]
    binding -->|Текстовое утверждение о карточке| none(["matchesCurrent = null"])
    field --> equal{"Совпадает?"}
    link --> equal
    equal -->|Да| current(["matchesCurrent = true"])
    equal -->|Нет| stale(["matchesCurrent = false<br/>Основание относится к сохранённой формулировке"])
```

### Частичное обновление утверждения

Инструмент `update_fact`.

```mermaid
flowchart TD
    input(["Проверенный id, необязательные statement и field"]) --> begin["BEGIN"]
    begin --> lock["Прочитать и защитить утверждение и субъект"]
    lock --> found{"Утверждение найдено?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| patch["Собрать итоговую формулировку и привязку<br/>При явной правке факта о связи взять её текущую ревизию"]
    patch --> changed{"Изменилось содержание или привязка?"}
    changed -->|Нет| commit
    changed -->|Да| valid{"Новая привязка допустима<br/>и соответствует текущему субъекту?"}
    valid -->|Недопустима или занята| invalid(["VALIDATION_ERROR"])
    valid -->|Снимок поля устарел| stale(["FACT_CHANGED"])
    valid -->|Да| reset["Удалить старое основание, затем ссылки"]
    reset --> update["Записать итоговую формулировку и снимок<br/>Увеличить revision"]
    update --> commit["COMMIT"]
    commit --> result(["Утверждение с актуальным состоянием записи"])
```

Для `field` пропуск сохраняет снимок, `null` снимает привязку, объект заменяет её.

### Удаление утверждения

Инструмент `delete_fact`. При удалении субъекта те же шаги очистки выполняются в транзакции удаления карточки или связи.

```mermaid
flowchart TD
    input(["Проверенный id"]) --> begin["BEGIN"]
    begin --> lock["Найти и защитить утверждение и субъект"]
    lock --> found{"Утверждение найдено?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| basis["Удалить основание"]
    basis --> evidence["Удалить ссылки на документы"]
    evidence --> fact["Удалить утверждение"]
    fact --> commit["COMMIT"]
    commit --> result(["ID удалённого утверждения<br/>Документы сохранены"])
```

## Ссылки и основание истины

### Проверка ревизии перед добавлением ссылки или выбором основания

```mermaid
flowchart TD
    input(["factId и expectedRevision внутри транзакции"]) --> lock["Найти и защитить утверждение и субъект"]
    lock --> found{"Утверждение найдено?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| revision{"expectedRevision равна сохранённой revision?"}
    revision -->|Нет| changed(["FACT_CHANGED"])
    revision -->|Да| current["Пересчитать matchesCurrent"]
    current --> stale{"Привязка устарела и записывается новая ссылка или основание?"}
    stale -->|Да| changed
    stale -->|Нет| ready(["Условие записи выполнено"])
```

При совпадающей ревизии снять основание можно и с устаревшей привязки. `matchesCurrent: null` допустим для самостоятельной формулировки.

### Добавление ссылки на документ

Инструмент `add_fact_evidence`.

```mermaid
flowchart TD
    input(["Проверенные factId, documentId, expectedRevision, locator и note"]) --> begin["BEGIN"]
    begin --> revision{"Проверка ревизии и привязки пройдена?"}
    revision -->|Нет| failed(["NOT_FOUND или FACT_CHANGED"])
    revision -->|Да| select["Найти документ по documentId"]
    select --> found{"Документ существует?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| insert["Вставить ссылку с серверным ID и обоими FK"]
    insert --> commit["COMMIT"]
    commit --> result(["Ссылка на документ для утверждения"])
```

### Удаление ссылки на документ

Инструмент `remove_fact_evidence`.

```mermaid
flowchart TD
    input(["Проверенные factId и evidenceId"]) --> begin["BEGIN"]
    begin --> select["Прочитать и защитить утверждение<br/>Найти ссылку по evidenceId"]
    select --> found{"Обе записи существуют?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| belongs{"Ссылка принадлежит утверждению?"}
    belongs -->|Нет| invalid(["VALIDATION_ERROR"])
    belongs -->|Да| chosen{"Ссылка выбрана основанием?"}
    chosen -->|Да| selected(["EVIDENCE_SELECTED"])
    chosen -->|Нет| remove["Удалить ссылку"]
    remove -->|Отказ FK основания| selected
    remove -->|Строка удалена| commit["COMMIT"]
    commit --> result(["ID удалённой ссылки"])
```

### Выбор или снятие основания истины

Инструмент `set_fact_basis`.

```mermaid
flowchart TD
    input(["Проверенные factId, expectedRevision и basis"]) --> owner{"Есть явное решение и полномочие владельца?"}
    owner -->|Нет| forbidden(["FORBIDDEN"])
    owner -->|Да| begin["BEGIN"]
    begin --> check{"Проверка ревизии и привязки пройдена?"}
    check -->|Нет| failed(["NOT_FOUND или FACT_CHANGED"])
    check -->|Да| choice{"Какое основание указано?"}
    choice -->|document| find["Найти ссылку по evidenceId"]
    find --> found{"Ссылка существует?"}
    found -->|Нет| missing(["NOT_FOUND"])
    found -->|Да| belongs{"Ссылка относится к этому factId?"}
    belongs -->|Нет| invalid(["VALIDATION_ERROR"])
    belongs -->|Да| upsert
    choice -->|owner_confirmed| confirmed["Установить evidence_id = NULL"]
    confirmed --> upsert["Вставить или заменить основание<br/>Записать decidedAt и проверить ограничения SQL"]
    choice -->|null| clear["Удалить строку основания"]
    clear --> commit["COMMIT"]
    upsert --> commit
    commit --> result(["Утверждение с актуальным основанием"])
```

## Конфликты записи

### Создание связи одновременно с удалением карточки

Оба варианта начинаются с существующих карточек `C1` и `C2` без связи между ними. У `C1` нет других связей.

```mermaid
flowchart TD
    race(["Параллельно создать C2 → C1 и удалить C1"]) --> first{"Какая транзакция зафиксирована первой?"}
    first -->|Создание связи| link["Удаление видит связь или получает отказ FK RESTRICT"]
    link --> blocked(["ENTITY_HAS_LINKS<br/>Карточки и связь доступны"])
    first -->|Удаление C1| card["Создание обнаруживает отсутствие цели или получает отказ FK"]
    card --> missing(["NOT_FOUND с endpoint = target<br/>C2 доступна, связь отсутствует"])
```

При подтверждённом временном откате применяется общий алгоритм повтора.

### Повторное или параллельное создание точного дубля

```mermaid
flowchart TD
    input(["Два create_link с одинаковым полным кортежем"]) --> existing{"Первая связь уже видна второй транзакции?"}
    existing -->|Да| precheck["Предварительная проверка выявляет дубль"]
    existing -->|Нет| constraint["Точное ограничение SQL или сериализация<br/>позволяют зафиксировать только одну связь"]
    precheck --> duplicate
    constraint --> duplicate(["Второй вызов получает DUPLICATE_LINK<br/>existingId указан, если ID известен"])
```

Исход при временном откате определяется после повтора на свежем состоянии. Если исчерпан предел повторов, применяется общий код `WRITE_RETRYABLE`.
