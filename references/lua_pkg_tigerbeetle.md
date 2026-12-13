# TigerBeetle Lua API (`pkg/tigerbeetle`)

Модуль есть только в сборках с TigerBeetle (в остальных `require("pkg/tigerbeetle")` даёт пустой модуль). Адрес кластера — `DAMU_TIGERBEETLE_HOST` (по умолчанию `3000`, через запятую для нескольких реплик), номер кластера — `DAMU_TIGERBEETLE_CLUSTER` (по умолчанию 0).

Справочник функций, доступных из Lua: параметры, возвращаемые значения, коды ошибок и готовые примеры с выводом через стандартный `print`.

### Инициализация модуля

    local pkg = require("pkg/tigerbeetle")

### Важные типы

**ID** передаются как HEX-строки Uint128. **amount** передается как десятичная строка. Это позволяет не терять точность больших чисел в Lua.

### Коды ошибок

| Код | Тип               | Описание                                                               |
|-----|-------------------|------------------------------------------------------------------------|
| 0   | OK                | Операция выполнена успешно.                                            |
| 1   | Invalid ID        | Некорректный TigerBeetle Uint128 ID.                                   |
| 2   | Invalid Amount    | Некорректная сумма transfer.                                           |
| 3   | Invalid Parameter | Некорректный параметр, тип, диапазон или batch-массив.                 |
| 100 | Client            | Ошибка инициализации/работы TigerBeetle client.                        |
| 101 | TigerBeetle       | TigerBeetle вернул status, отличный от Created, или неожиданный ответ. |
| 404 | Not Found         | Account или transfer не найден.                                        |

## Контроль остатков: как запретить уход в минус

Для контроля доступного остатка не нужно сначала читать баланс и затем вручную решать, разрешать ли перевод. Ограничение должно быть установлено непосредственно на счете TigerBeetle.

[\#](#balance-control)

### Главный принцип

• Если остаток считается как `credits_posted - debits_posted`, создавайте счет с флагом `debits_must_not_exceed_credits`.

• TigerBeetle сам атомарно отклонит transfer, который привел бы к превышению дебета над кредитом.

• Проверка выполняется внутри TigerBeetle, поэтому конкурентные запросы не смогут одновременно списать один и тот же остаток.

• Флаг нужно задать при создании счета. После создания обычные поля account изменить нельзя.

### Как TigerBeetle проверяет остаток

``` signature
debits_pending + debits_posted + transfer.amount > credits_posted
```

Если это условие выполняется, TigerBeetle отклоняет transfer. Благодаря `debits_pending` в проверку входят и уже зарезервированные суммы pending-transfer.

### Создание счета с запретом отрицательного остатка

В этой Lua-обертке используется `pkg.AccountFlags()`. Второй параметр — это `debitsMustNotExceedCredits`.

Счет, который нельзя увести в минус

Копировать

```
local pkg = require("pkg/tigerbeetle")

local accountId, err, code = pkg.ID()

print("accountId =", accountId)
print("err =", err)
print("code =", code)

local flags = pkg.AccountFlags(
    0, -- linked
    1, -- debitsMustNotExceedCredits: ЗАПРЕТ УХОДА В МИНУС
    0, -- creditsMustNotExceedDebits
    1  -- history
)

print("flags =", flags)

local result, err, code = pkg.CreateAccountEx(
    accountId,
    1,      -- ledger
    718,    -- code
    flags,
    "0",  -- userData128
    "0",  -- userData64
    0       -- userData32
)

print("result =", result)
print("err =", err)
print("code =", code)

if result then
    print("id =", result.id)
    print("status =", result.status)
    print("timestamp =", result.timestamp)
end
```

Пример вывода

``` output
accountId = 019d...
err =
code = 0
flags = 10
result = table: ...
err =
code = 0
id = 019d...
status = AccountCreated
timestamp = 178804...
```

### Пример контроля при списании

Допустим, у счета:

    credits_posted = 1000
    debits_posted  = 700
    debits_pending = 0

    доступный остаток = 1000 - 700 = 300

Перевод на 200 пройдет:

    0 + 700 + 200 = 900
    900 <= 1000

Следующий перевод на 150 уже не пройдет:

    0 + 900 + 150 = 1050
    1050 > 1000

    TigerBeetle отклонит transfer.

Попытка списания

Копировать

```
local pkg = require("pkg/tigerbeetle")

local transferId, err, code = pkg.ID()

local result, err, code = pkg.CreateTransfer(
    transferId,
    accountId,        -- debit account
    destinationId,    -- credit account
    "200",
    1,
    100
)

print("result =", result)
print("err =", err)
print("code =", code)

if result then
    print("id =", result.id)
    print("status =", result.status)
    print("timestamp =", result.timestamp)
end

if code ~= 0 then
    print("Списание отклонено TigerBeetle")
    print("Причина =", err)
end
```

Пример вывода при успешном списании

``` output
result = table: ...
err =
code = 0
id = 019e...
status = TransferCreated
timestamp = 178804...
```

### Почему не надо делать GetBalance → проверка → CreateTransfer

• Между чтением баланса и созданием transfer другой запрос может уже изменить остаток.

• Такая проверка на уровне Lua создает race condition.

• `GetBalance` полезен для отображения остатка, отчетов и бизнес-логики, но не должен быть единственной защитой от перерасхода.

    -- НЕ НАДЕЖНАЯ защита от минуса

    local data, err, code = pkg.GetBalance(accountId)

    if code == 0 and tonumber(data.balance) >= 100 then
        -- Между GetBalance и CreateTransfer
        -- другой запрос уже мог списать деньги.
        pkg.CreateTransfer(...)
    end

### Что происходит при двух одновременных списаниях

    остаток = 100

    Запрос A хочет списать 80
    Запрос B хочет списать 80

    Без ограничения:
    A прочитал 100
    B прочитал 100
    оба решили, что денег достаточно

    С debits_must_not_exceed_credits:
    один transfer пройдет,
    второй будет отклонен TigerBeetle.

### Pending transfer и резервирование

Pending-transfer резервирует сумму в `debits_pending`. Поэтому зарезервированную сумму нельзя повторно потратить до завершения, отмены или истечения pending-transfer.

    credits_posted = 1000
    debits_posted  = 600
    debits_pending = 300

    доступно для нового списания:

    1000 - 600 - 300 = 100

Попытка зарезервировать еще 150 будет отклонена:

    300 + 600 + 150 = 1050
    1050 > 1000

### Пример для склада

Такой механизм можно использовать не только для денег, но и для количественного учета товара:

    credits = приход товара
    debits  = расход товара

    остаток = credits_posted - debits_posted

Если складской счет создан с `debits_must_not_exceed_credits`, TigerBeetle не позволит провести расход больше доступного количества.

Создание складского счета

Копировать

```
local pkg = require("pkg/tigerbeetle")

local stockAccountId, _, _ = pkg.ID()

local stockFlags = pkg.AccountFlags(
    0,
    1, -- расход не может превысить приход
    0,
    1
)

local result, err, code = pkg.CreateAccountEx(
    stockAccountId,
    10,       -- ledger склада
    1001,     -- code товара/типа складского счета
    stockFlags,
    "0",
    "0",
    0
)

print("stockAccountId =", stockAccountId)
print("result =", result)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
stockAccountId = 019f...
result = table: ...
err =
code = 0
```

### Кратко

| Задача                                  | Что использовать                                                        |
|-----------------------------------------|-------------------------------------------------------------------------|
| Не разрешать отрицательный остаток      | `AccountFlags(0, 1, 0, ...)`                                            |
| Показать текущий остаток                | `GetBalance`                                                            |
| Получить несколько остатков             | `GetBalances`                                                           |
| Зарезервировать остаток                 | Pending transfer                                                        |
| Защититься от конкурентного перерасхода | Ограничение TigerBeetle на account, а не предварительная проверка в Lua |

Служебные

## ID

Генерирует новый уникальный TigerBeetle Uint128 ID и возвращает его как HEX-строку.

[\#](#id)

### Вызов

``` signature
local id, err, code = pkg.ID()
```

### Входящие параметры

Параметров нет.

### Результат

| Результат | Тип     | Описание                              |
|-----------|---------|---------------------------------------|
| id        | string  | Новый Uint128 ID в HEX-представлении. |
| err       | string  | Пустая строка "" при успехе.          |
| code      | integer | 0 при успехе.                         |

• ID возвращается как HEX-строка. Для хранения ID в Lua лучше всегда использовать string.

### Примеры

Создать один ID

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id, err, code = pkg.ID()

print("id =", id)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
id = 019d2b8c...
err =
code = 0
```

Создать несколько ID

Копировать

```
local pkg = require("pkg/tigerbeetle")

local accountId1, err1, code1 = pkg.ID()
local accountId2, err2, code2 = pkg.ID()

print("accountId1 =", accountId1)
print("err1 =", err1)
print("code1 =", code1)

print("accountId2 =", accountId2)
print("err2 =", err2)
print("code2 =", code2)
```

Пример вывода

``` output
accountId1 = 019d2b8c...
err1 =
code1 = 0
accountId2 = 019d2b8d...
err2 =
code2 = 0
```

Служебные

## Ping

Проверяет, что клиент TigerBeetle может быть инициализирован с текущими настройками подключения.

[\#](#ping)

### Вызов

``` signature
local ok, err, code = pkg.Ping()
```

### Входящие параметры

Параметров нет.

### Результат

| Результат | Тип     | Описание                                                   |
|-----------|---------|------------------------------------------------------------|
| ok        | boolean | true при успешной инициализации клиента, false при ошибке. |
| err       | string  | Пустая строка "" при успехе или текст ошибки.              |
| code      | integer | 0 при успехе, 100 при ошибке клиента.                      |

• Функция проверяет инициализацию клиента. Она не создает счета и переводы.

### Примеры

Обычная проверка

Копировать

```
local pkg = require("pkg/tigerbeetle")

local ok, err, code = pkg.Ping()

print("ok =", ok)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
ok = true
err =
code = 0
```

Обработка ошибки

Копировать

```
local pkg = require("pkg/tigerbeetle")

local ok, err, code = pkg.Ping()

if not ok then
    print("TigerBeetle недоступен")
    print("err =", err)
    print("code =", code)
else
    print("TigerBeetle доступен")
    print("ok =", ok)
    print("err =", err)
    print("code =", code)
end
```

Пример вывода

``` output
TigerBeetle доступен
ok = true
err =
code = 0
```

Счета

## CreateAccount

Создает один простой счет TigerBeetle без дополнительных user data и flags.

[\#](#createaccount)

### Вызов

``` signature
local result, err, code = pkg.CreateAccount(id, ledger, accountCode)
```

### Входящие параметры

| Параметр    | Тип     | Описание                                           |
|-------------|---------|----------------------------------------------------|
| id          | string  | Обязательный Uint128 ID счета в HEX-представлении. |
| ledger      | integer | Обязательный номер ledger, диапазон uint32.        |
| accountCode | integer | Обязательный код типа счета, диапазон 0..65535.    |

### Результат

| Результат | Тип        | Описание                                                                      |
|-----------|------------|-------------------------------------------------------------------------------|
| result    | table\|nil | Таблица { id, status, timestamp } или nil при ошибке до получения результата. |
| err       | string     | Пустая строка "" при успехе или текст ошибки/status.                          |
| code      | integer    | 0 при AccountCreated; 1/3/100/101 при ошибках.                                |

• flags = 0, user_data\_\* = 0, timestamp задается TigerBeetle.

### Примеры

Создать счет

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id, idErr, idCode = pkg.ID()
print("id =", id)
print("idErr =", idErr)
print("idCode =", idCode)

local result, err, code = pkg.CreateAccount(
    id,
    1,
    718
)

print("result.id =", result and result.id)
print("result.status =", result and result.status)
print("result.timestamp =", result and result.timestamp)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
result.id = 019d2b8c...
result.status = AccountCreated
result.timestamp = 178804...
err =
code = 0
```

Проверить ошибку создания

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id, _, _ = pkg.ID()

local result, err, code = pkg.CreateAccount(id, 1, 718)

if code ~= 0 then
    print("Счет не создан")
    print("result =", result)
    print("err =", err)
    print("code =", code)
else
    print("Счет создан")
    print("id =", result.id)
    print("status =", result.status)
    print("timestamp =", result.timestamp)
    print("err =", err)
    print("code =", code)
end
```

Пример вывода

``` output
Счет создан
id = 019d2b8c...
status = AccountCreated
timestamp = 178804...
err =
code = 0
```

Счета

## CreateAccountEx

Создает один счет с flags и пользовательскими полями user_data_128, user_data_64 и user_data_32.

[\#](#createaccountex)

### Вызов

``` signature
local result, err, code = pkg.CreateAccountEx(id, ledger, accountCode, flags, userData128, userData64, userData32)
```

### Входящие параметры

| Параметр    | Тип     | Описание                                          |
|-------------|---------|---------------------------------------------------|
| id          | string  | Uint128 ID счета в HEX.                           |
| ledger      | integer | Ledger, uint32.                                   |
| accountCode | integer | Код счета, uint16.                                |
| flags       | integer | Битовая маска AccountFlags, uint16.               |
| userData128 | string  | Uint128 HEX. Для нулевого значения передайте "0". |
| userData64  | string  | uint64 в десятичной строке. Например "123".       |
| userData32  | integer | uint32.                                           |

### Результат

| Результат | Тип        | Описание                               |
|-----------|------------|----------------------------------------|
| result    | table\|nil | Таблица { id, status, timestamp }.     |
| err       | string     | "" при успехе или текст ошибки/status. |
| code      | integer    | 0 при успехе.                          |

• Для построения flags удобно использовать pkg.AccountFlags(...).

### Примеры

Счет с ограничением дебета

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id, _, _ = pkg.ID()

local flags = pkg.AccountFlags(
    0, -- linked
    1, -- debitsMustNotExceedCredits
    0, -- creditsMustNotExceedDebits
    1  -- history
)

print("flags =", flags)

local result, err, code = pkg.CreateAccountEx(
    id,
    1,
    718,
    flags,
    "0",
    "123",
    10
)

print("result.id =", result and result.id)
print("result.status =", result and result.status)
print("result.timestamp =", result and result.timestamp)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
flags = 10
result.id = 019d2b8c...
result.status = AccountCreated
result.timestamp = 178804...
err =
code = 0
```

Счет без flags, но с user data

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id, _, _ = pkg.ID()

local result, err, code = pkg.CreateAccountEx(
    id,
    7,
    200,
    0,
    "abcdef",
    "900001",
    42
)

print("id =", result and result.id)
print("status =", result and result.status)
print("timestamp =", result and result.timestamp)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
id = 019d2b8c...
status = AccountCreated
timestamp = 178804...
err =
code = 0
```

Счета

## CreateAccounts

Пакетно создает несколько счетов одним вызовом TigerBeetle CreateAccounts.

[\#](#luacreateaccounts)

### Вызов

``` signature
local results, err, code = pkg.CreateAccounts(accounts)
```

### Входящие параметры

| Параметр                    | Тип             | Описание                                      |
|-----------------------------|-----------------|-----------------------------------------------|
| accounts                    | table\[\]       | Последовательный Lua-массив с индексами 1..N. |
| accounts\[i\].id            | string          | Обязательно. Uint128 ID счета в HEX.          |
| accounts\[i\].ledger        | integer         | Обязательно. uint32.                          |
| accounts\[i\].code          | integer         | Обязательно. uint16.                          |
| accounts\[i\].flags         | integer         | Необязательно. uint16, по умолчанию 0.        |
| accounts\[i\].user_data_128 | string          | Необязательно. HEX, по умолчанию "0".         |
| accounts\[i\].user_data_64  | string\|integer | Необязательно. uint64, по умолчанию 0.        |
| accounts\[i\].user_data_32  | integer         | Необязательно. uint32, по умолчанию 0.        |

### Результат

| Результат | Тип            | Описание                                                                                        |
|-----------|----------------|-------------------------------------------------------------------------------------------------|
| results   | table\[\]\|nil | Для каждого элемента: { index, id, status, timestamp }.                                         |
| err       | string         | "" если все счета созданы; иначе первая обнаруженная ошибка/status.                             |
| code      | integer        | 0 если все AccountCreated; 101 при TigerBeetle status error; другие коды при валидации/клиенте. |

• Массив должен иметь последовательные индексы 1..N без пропусков.

• Если один status не AccountCreated, results все равно содержит ответы TigerBeetle для пакета.

### Примеры

Создать два простых счета

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id1, _, _ = pkg.ID()
local id2, _, _ = pkg.ID()

local results, err, code = pkg.CreateAccounts({
    {
        id = id1,
        ledger = 1,
        code = 718
    },
    {
        id = id2,
        ledger = 1,
        code = 718
    }
})

print("err =", err)
print("code =", code)

if results then
    for i, r in ipairs(results) do
        print("result", i)
        print("index =", r.index)
        print("id =", r.id)
        print("status =", r.status)
        print("timestamp =", r.timestamp)
    end
end
```

Пример вывода

``` output
err =
code = 0
result 1
index = 1
id = 019d...
status = AccountCreated
timestamp = 178804...
result 2
index = 2
id = 019d...
status = AccountCreated
timestamp = 178804...
```

Пакет с flags и user data

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id1, _, _ = pkg.ID()
local id2, _, _ = pkg.ID()

local historyFlags = pkg.AccountFlags(0, 0, 0, 1)
print("historyFlags =", historyFlags)

local results, err, code = pkg.CreateAccounts({
    {
        id = id1,
        ledger = 10,
        code = 100,
        flags = historyFlags,
        user_data_64 = "501",
        user_data_32 = 1
    },
    {
        id = id2,
        ledger = 10,
        code = 100,
        flags = historyFlags,
        user_data_128 = "abcdef",
        user_data_64 = "502",
        user_data_32 = 2
    }
})

print("results =", results)
print("err =", err)
print("code =", code)

if results then
    for _, r in ipairs(results) do
        print(r.index, r.id, r.status, r.timestamp)
    end
end
```

Пример вывода

``` output
historyFlags = 8
results = table: ...
err =
code = 0
1  019d...  AccountCreated  178804...
2  019d...  AccountCreated  178804...
```

Обработка частичной ошибки TigerBeetle

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id1, _, _ = pkg.ID()
local id2, _, _ = pkg.ID()

local results, err, code = pkg.CreateAccounts({
    { id = id1, ledger = 1, code = 718 },
    { id = id2, ledger = 1, code = 718 }
})

print("err =", err)
print("code =", code)

if results then
    for _, r in ipairs(results) do
        print(
            "index =", r.index,
            "id =", r.id,
            "status =", r.status,
            "timestamp =", r.timestamp
        )
    end
end

if code ~= 0 then
    print("В пакете есть ошибка:", err)
end
```

Пример вывода

``` output
err =
code = 0
index = 1 id = 019d... status = AccountCreated timestamp = 178804...
index = 2 id = 019d... status = AccountCreated timestamp = 178804...
```

Счета

## CreateAccountsEx

Пакетный аналог `CreateAccountEx`. Создает несколько счетов одним запросом TigerBeetle и требует явно указать расширенные поля каждого счета.

[\#](#createaccountsex)

### Вызов

``` signature
local results, err, code = pkg.CreateAccountsEx(accounts)
```

### Входящие параметры

| Параметр                    | Тип             | Описание                                                                                     |
|-----------------------------|-----------------|----------------------------------------------------------------------------------------------|
| accounts                    | table\[\]       | Последовательный Lua-массив счетов с индексами 1..N.                                         |
| accounts\[i\].id            | string          | Обязательно. Uint128 ID счета в HEX.                                                         |
| accounts\[i\].ledger        | integer         | Обязательно. Ledger, диапазон uint32.                                                        |
| accounts\[i\].code          | integer         | Обязательно. Код счета, диапазон uint16.                                                     |
| accounts\[i\].flags         | integer         | Обязательно. Битовая маска AccountFlags, uint16. Для отсутствия флагов передайте 0.          |
| accounts\[i\].user_data_128 | string          | Обязательно. Uint128 HEX. Для нулевого значения передайте "0".                               |
| accounts\[i\].user_data_64  | string\|integer | Обязательно. uint64. Для больших значений рекомендуется строка. Для нуля можно передать "0". |
| accounts\[i\].user_data_32  | integer         | Обязательно. uint32. Для нулевого значения передайте 0.                                      |

### Результат

| Результат | Тип            | Описание                                                                                                               |
|-----------|----------------|------------------------------------------------------------------------------------------------------------------------|
| results   | table\[\]\|nil | Для каждого входного счета: `{ index, id, status, timestamp }`.                                                        |
| err       | string         | Пустая строка при полном успехе. При ошибке содержит текст валидации, клиента или первый ошибочный TigerBeetle status. |
| code      | integer        | 0 если все счета созданы; 1/3/100/101 при ошибках.                                                                     |

• В отличие от `CreateAccounts`, расширенные поля здесь обязательны. Это делает вызов явным и симметричным одиночному `CreateAccountEx`.

• Все счета отправляются в TigerBeetle одним `CreateAccounts` запросом.

• Для запрета отрицательного остатка используйте `pkg.AccountFlags(0, 1, 0, ...)` и передайте полученную маску в `flags`.

• Массив должен иметь последовательные индексы 1..N без пропусков.

### Примеры

Создать два расширенных счета

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id1, _, _ = pkg.ID()
local id2, _, _ = pkg.ID()

local results, err, code = pkg.CreateAccountsEx({
    {
        id = id1,
        ledger = 1,
        code = 718,
        flags = 0,
        user_data_128 = "0",
        user_data_64 = "501",
        user_data_32 = 1
    },
    {
        id = id2,
        ledger = 1,
        code = 718,
        flags = 0,
        user_data_128 = "abcdef",
        user_data_64 = "502",
        user_data_32 = 2
    }
})

print("results =", results)
print("err =", err)
print("code =", code)

if results then
    for _, r in ipairs(results) do
        print("index =", r.index)
        print("id =", r.id)
        print("status =", r.status)
        print("timestamp =", r.timestamp)
    end
end
```

Пример вывода

``` output
results = table: ...
err =
code = 0
index = 1
id = 019d...
status = AccountCreated
timestamp = 178804...
index = 2
id = 019e...
status = AccountCreated
timestamp = 178804...
```

Пакет счетов с контролем остатка

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id1, _, _ = pkg.ID()
local id2, _, _ = pkg.ID()

local balanceFlags = pkg.AccountFlags(
    0, -- linked
    1, -- debitsMustNotExceedCredits
    0, -- creditsMustNotExceedDebits
    1  -- history
)

print("balanceFlags =", balanceFlags)

local results, err, code = pkg.CreateAccountsEx({
    {
        id = id1,
        ledger = 10,
        code = 1001,
        flags = balanceFlags,
        user_data_128 = "0",
        user_data_64 = "10001",
        user_data_32 = 1
    },
    {
        id = id2,
        ledger = 10,
        code = 1001,
        flags = balanceFlags,
        user_data_128 = "0",
        user_data_64 = "10002",
        user_data_32 = 2
    }
})

print("err =", err)
print("code =", code)

if results then
    for _, r in ipairs(results) do
        print(r.index, r.id, r.status, r.timestamp)
    end
end
```

Пример вывода

``` output
balanceFlags = 10
err =
code = 0
1  019d...  AccountCreated  178804...
2  019e...  AccountCreated  178804...
```

Проверка обязательных Ex-полей

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id, _, _ = pkg.ID()

-- Специально не передаем flags.
local results, err, code = pkg.CreateAccountsEx({
    {
        id = id,
        ledger = 1,
        code = 718,
        user_data_128 = "0",
        user_data_64 = "0",
        user_data_32 = 0
    }
})

print("results =", results)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
results = nil
err = account 1: flags is required
code = 3
```

Счета

## LookupAccount

Ищет один счет по TigerBeetle ID и возвращает его текущее состояние и флаги.

[\#](#lookupaccount)

### Вызов

``` signature
local account, err, code = pkg.LookupAccount(id)
```

### Входящие параметры

| Параметр | Тип    | Описание                |
|----------|--------|-------------------------|
| id       | string | Uint128 ID счета в HEX. |

### Результат

| Результат | Тип        | Описание                                                  |
|-----------|------------|-----------------------------------------------------------|
| account   | table\|nil | Полная таблица счета или nil, если счет не найден/ошибка. |
| err       | string     | "" при успехе; "account not found" при отсутствии счета.  |
| code      | integer    | 0 при успехе, 404 если счет не найден.                    |

#### Поля результирующей таблицы

`id``debits_pending``debits_posted``credits_pending``credits_posted``user_data_128``user_data_64``user_data_32``ledger``code``flags``timestamp``flag_linked``flag_debits_must_not_exceed_credits``flag_credits_must_not_exceed_debits``flag_history``flag_imported``flag_closed`

• Большие числовые значения балансов и timestamp возвращаются строками, чтобы Lua number не терял точность.

### Примеры

Получить основные поля счета

Копировать

```
local pkg = require("pkg/tigerbeetle")

local account, err, code = pkg.LookupAccount(accountId)

print("err =", err)
print("code =", code)

if account then
    print("id =", account.id)
    print("ledger =", account.ledger)
    print("account code =", account.code)
    print("debits_posted =", account.debits_posted)
    print("credits_posted =", account.credits_posted)
    print("timestamp =", account.timestamp)
end
```

Пример вывода

``` output
err =
code = 0
id = 019d...
ledger = 1
account code = 718
debits_posted = 250
credits_posted = 1000
timestamp = 178804...
```

Проверить flags и user data

Копировать

```
local pkg = require("pkg/tigerbeetle")

local account, err, code = pkg.LookupAccount(accountId)

print("account =", account)
print("err =", err)
print("code =", code)

if account then
    print("flags =", account.flags)
    print("history =", account.flag_history)
    print("linked =", account.flag_linked)
    print("closed =", account.flag_closed)
    print("user_data_128 =", account.user_data_128)
    print("user_data_64 =", account.user_data_64)
    print("user_data_32 =", account.user_data_32)
end
```

Пример вывода

``` output
account = table: ...
err =
code = 0
flags = 8
history = true
linked = false
closed = false
user_data_128 = 0
user_data_64 = 123
user_data_32 = 10
```

Счет не найден

Копировать

```
local pkg = require("pkg/tigerbeetle")

local account, err, code = pkg.LookupAccount("1")

print("account =", account)
print("err =", err)
print("code =", code)

if code == 404 then
    print("Счет не найден")
end
```

Пример вывода

``` output
account = nil
err = account not found
code = 404
Счет не найден
```

Переводы

## CreateTransfer

Создает один простой перевод между двумя счетами.

[\#](#createtransfer)

### Вызов

``` signature
local result, err, code = pkg.CreateTransfer(id, debitAccountId, creditAccountId, amount, ledger, transferCode)
```

### Входящие параметры

| Параметр        | Тип     | Описание                                  |
|-----------------|---------|-------------------------------------------|
| id              | string  | Uint128 ID перевода в HEX.                |
| debitAccountId  | string  | ID дебетового счета в HEX.                |
| creditAccountId | string  | ID кредитового счета в HEX.               |
| amount          | string  | Сумма в ДЕСЯТИЧНОЙ строке, например "25". |
| ledger          | integer | Ledger, uint32.                           |
| transferCode    | integer | Код перевода, uint16.                     |

### Результат

| Результат | Тип        | Описание                               |
|-----------|------------|----------------------------------------|
| result    | table\|nil | Таблица { id, status, timestamp }.     |
| err       | string     | "" при успехе или текст ошибки/status. |
| code      | integer    | 0 при TransferCreated.                 |

• amount передается как десятичная строка. Строка "25" означает число 25, а не HEX 0x25.

### Примеры

Перевести 25 единиц

Копировать

```
local pkg = require("pkg/tigerbeetle")

local transferId, _, _ = pkg.ID()

local result, err, code = pkg.CreateTransfer(
    transferId,
    debitAccountId,
    creditAccountId,
    "25",
    1,
    100
)

print("result.id =", result and result.id)
print("result.status =", result and result.status)
print("result.timestamp =", result and result.timestamp)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
result.id = 019d...
result.status = TransferCreated
result.timestamp = 178804...
err =
code = 0
```

Перевести большую сумму

Копировать

```
local pkg = require("pkg/tigerbeetle")

local transferId, _, _ = pkg.ID()

local result, err, code = pkg.CreateTransfer(
    transferId,
    debitAccountId,
    creditAccountId,
    "100000000000000000000",
    1,
    101
)

print("result =", result)
print("err =", err)
print("code =", code)

if result then
    print("id =", result.id)
    print("status =", result.status)
    print("timestamp =", result.timestamp)
end
```

Пример вывода

``` output
result = table: ...
err =
code = 0
id = 019d...
status = TransferCreated
timestamp = 178804...
```

Переводы

## CreateTransferEx

Создает расширенный перевод с flags, pending_id, timeout и user data.

[\#](#createtransferex)

### Вызов

``` signature
local result, err, code = pkg.CreateTransferEx(id, debitAccountId, creditAccountId, amount, ledger, transferCode, flags, pendingId, timeout, userData128, userData64, userData32)
```

### Входящие параметры

| Параметр        | Тип     | Описание                             |
|-----------------|---------|--------------------------------------|
| id              | string  | ID перевода, HEX.                    |
| debitAccountId  | string  | ID дебетового счета, HEX.            |
| creditAccountId | string  | ID кредитового счета, HEX.           |
| amount          | string  | Десятичная строка суммы.             |
| ledger          | integer | Ledger, uint32.                      |
| transferCode    | integer | Код перевода, uint16.                |
| flags           | integer | Битовая маска TransferFlags, uint16. |
| pendingId       | string  | ID pending transfer в HEX или "0".   |
| timeout         | integer | Timeout, uint32.                     |
| userData128     | string  | HEX или "0".                         |
| userData64      | string  | uint64 десятичной строкой.           |
| userData32      | integer | uint32.                              |

### Результат

| Результат | Тип        | Описание                               |
|-----------|------------|----------------------------------------|
| result    | table\|nil | Таблица { id, status, timestamp }.     |
| err       | string     | "" при успехе или текст ошибки/status. |
| code      | integer    | 0 при TransferCreated.                 |

• Для flags используйте pkg.TransferFlags(linked, pending, postPendingTransfer, voidPendingTransfer).

### Примеры

Обычный transfer через расширенный метод

Копировать

```
local pkg = require("pkg/tigerbeetle")

local transferId, _, _ = pkg.ID()
local flags = pkg.TransferFlags(0, 0, 0, 0)

print("flags =", flags)

local result, err, code = pkg.CreateTransferEx(
    transferId,
    debitAccountId,
    creditAccountId,
    "5000",
    1,
    100,
    flags,
    "0",
    0,
    "0",
    "123",
    10
)

print("id =", result and result.id)
print("status =", result and result.status)
print("timestamp =", result and result.timestamp)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
flags = 0
id = 019d...
status = TransferCreated
timestamp = 178804...
err =
code = 0
```

Создать pending transfer

Копировать

```
local pkg = require("pkg/tigerbeetle")

local transferId, _, _ = pkg.ID()
local flags = pkg.TransferFlags(
    0, -- linked
    1, -- pending
    0, -- postPendingTransfer
    0  -- voidPendingTransfer
)

local result, err, code = pkg.CreateTransferEx(
    transferId,
    debitAccountId,
    creditAccountId,
    "1500",
    1,
    200,
    flags,
    "0",
    30,
    "0",
    "90001",
    7
)

print("flags =", flags)
print("result.id =", result and result.id)
print("result.status =", result and result.status)
print("result.timestamp =", result and result.timestamp)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
flags = 2
result.id = 019d...
result.status = TransferCreated
result.timestamp = 178804...
err =
code = 0
```

Переводы

## CreateTransfers

Пакетно создает несколько переводов одним вызовом TigerBeetle CreateTransfers.

[\#](#luacreatetransfers)

### Вызов

``` signature
local results, err, code = pkg.CreateTransfers(transfers)
```

### Входящие параметры

| Параметр                         | Тип             | Описание                                |
|----------------------------------|-----------------|-----------------------------------------|
| transfers                        | table\[\]       | Последовательный Lua-массив 1..N.       |
| transfers\[i\].id                | string          | Обязательно. ID transfer, HEX.          |
| transfers\[i\].debit_account_id  | string          | Обязательно. ID дебетового счета, HEX.  |
| transfers\[i\].credit_account_id | string          | Обязательно. ID кредитового счета, HEX. |
| transfers\[i\].amount            | string\|integer | Обязательно. Десятичная сумма.          |
| transfers\[i\].ledger            | integer         | Обязательно. uint32.                    |
| transfers\[i\].code              | integer         | Обязательно. uint16.                    |
| transfers\[i\].flags             | integer         | Необязательно. uint16, default 0.       |
| transfers\[i\].pending_id        | string          | Необязательно. HEX или "0".             |
| transfers\[i\].timeout           | integer         | Необязательно. uint32, default 0.       |
| transfers\[i\].user_data_128     | string          | Необязательно. HEX.                     |
| transfers\[i\].user_data_64      | string\|integer | Необязательно. uint64.                  |
| transfers\[i\].user_data_32      | integer         | Необязательно. uint32.                  |

### Результат

| Результат | Тип            | Описание                                                                             |
|-----------|----------------|--------------------------------------------------------------------------------------|
| results   | table\[\]\|nil | Элементы { index, id, status, timestamp }.                                           |
| err       | string         | "" если весь пакет создан; иначе первая ошибка/status.                               |
| code      | integer        | 0 если все TransferCreated; 101 при status error; другие коды при валидации/клиенте. |

• Все transfers отправляются одним CreateTransfers вызовом.

• Индексы Lua-массива должны быть последовательными начиная с 1.

### Примеры

Два перевода одним запросом

Копировать

```
local pkg = require("pkg/tigerbeetle")

local transferId1, _, _ = pkg.ID()
local transferId2, _, _ = pkg.ID()

local results, err, code = pkg.CreateTransfers({
    {
        id = transferId1,
        debit_account_id = accountA,
        credit_account_id = accountB,
        amount = "100",
        ledger = 1,
        code = 100
    },
    {
        id = transferId2,
        debit_account_id = accountB,
        credit_account_id = accountC,
        amount = "250",
        ledger = 1,
        code = 100
    }
})

print("err =", err)
print("code =", code)

if results then
    for _, r in ipairs(results) do
        print("index =", r.index)
        print("id =", r.id)
        print("status =", r.status)
        print("timestamp =", r.timestamp)
    end
end
```

Пример вывода

``` output
err =
code = 0
index = 1
id = 019d...
status = TransferCreated
timestamp = 178804...
index = 2
id = 019d...
status = TransferCreated
timestamp = 178804...
```

Пакет transfers с user data

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id1, _, _ = pkg.ID()
local id2, _, _ = pkg.ID()

local results, err, code = pkg.CreateTransfers({
    {
        id = id1,
        debit_account_id = accountA,
        credit_account_id = accountB,
        amount = "500",
        ledger = 5,
        code = 300,
        user_data_64 = "10001",
        user_data_32 = 1
    },
    {
        id = id2,
        debit_account_id = accountA,
        credit_account_id = accountC,
        amount = "700",
        ledger = 5,
        code = 300,
        user_data_128 = "abcdef",
        user_data_64 = "10002",
        user_data_32 = 2
    }
})

print("results =", results)
print("err =", err)
print("code =", code)

if results then
    for i, r in ipairs(results) do
        print(i, r.id, r.status, r.timestamp)
    end
end
```

Пример вывода

``` output
results = table: ...
err =
code = 0
1  019d...  TransferCreated  178804...
2  019d...  TransferCreated  178804...
```

Пакет pending transfers

Копировать

```
local pkg = require("pkg/tigerbeetle")

local id1, _, _ = pkg.ID()
local id2, _, _ = pkg.ID()
local pendingFlags = pkg.TransferFlags(0, 1, 0, 0)

local results, err, code = pkg.CreateTransfers({
    {
        id = id1,
        debit_account_id = accountA,
        credit_account_id = accountB,
        amount = "1000",
        ledger = 1,
        code = 200,
        flags = pendingFlags,
        timeout = 60
    },
    {
        id = id2,
        debit_account_id = accountA,
        credit_account_id = accountC,
        amount = "2000",
        ledger = 1,
        code = 200,
        flags = pendingFlags,
        timeout = 60
    }
})

print("pendingFlags =", pendingFlags)
print("err =", err)
print("code =", code)

if results then
    for _, r in ipairs(results) do
        print(r.index, r.id, r.status, r.timestamp)
    end
end
```

Пример вывода

``` output
pendingFlags = 2
err =
code = 0
1  019d...  TransferCreated  178804...
2  019d...  TransferCreated  178804...
```

Переводы

## LookupTransfer

Ищет один transfer по ID и возвращает все основные поля TigerBeetle transfer.

[\#](#lookuptransfer)

### Вызов

``` signature
local transfer, err, code = pkg.LookupTransfer(id)
```

### Входящие параметры

| Параметр | Тип    | Описание                   |
|----------|--------|----------------------------|
| id       | string | Uint128 ID transfer в HEX. |

### Результат

| Результат | Тип        | Описание                                                     |
|-----------|------------|--------------------------------------------------------------|
| transfer  | table\|nil | Полная таблица transfer или nil.                             |
| err       | string     | "" при успехе; "transfer not found" если запись отсутствует. |
| code      | integer    | 0 при успехе, 404 если transfer не найден.                   |

#### Поля результирующей таблицы

`id``debit_account_id``credit_account_id``amount``pending_id``user_data_128``user_data_64``user_data_32``timeout``ledger``code``flags``timestamp``flag_linked``flag_pending``flag_post_pending_transfer``flag_void_pending_transfer``flag_balancing_debit``flag_balancing_credit``flag_closing_debit``flag_closing_credit``flag_imported`

• amount и timestamp возвращаются строками.

### Примеры

Получить transfer

Копировать

```
local pkg = require("pkg/tigerbeetle")

local transfer, err, code = pkg.LookupTransfer(transferId)

print("err =", err)
print("code =", code)

if transfer then
    print("id =", transfer.id)
    print("debit_account_id =", transfer.debit_account_id)
    print("credit_account_id =", transfer.credit_account_id)
    print("amount =", transfer.amount)
    print("ledger =", transfer.ledger)
    print("transfer code =", transfer.code)
    print("timestamp =", transfer.timestamp)
end
```

Пример вывода

``` output
err =
code = 0
id = 019d...
debit_account_id = 019d...
credit_account_id = 019d...
amount = 500
ledger = 1
transfer code = 100
timestamp = 178804...
```

Получить flags transfer

Копировать

```
local pkg = require("pkg/tigerbeetle")

local transfer, err, code = pkg.LookupTransfer(transferId)

print("transfer =", transfer)
print("err =", err)
print("code =", code)

if transfer then
    print("flags =", transfer.flags)
    print("pending =", transfer.flag_pending)
    print("linked =", transfer.flag_linked)
    print("post_pending =", transfer.flag_post_pending_transfer)
    print("void_pending =", transfer.flag_void_pending_transfer)
    print("pending_id =", transfer.pending_id)
    print("timeout =", transfer.timeout)
end
```

Пример вывода

``` output
transfer = table: ...
err =
code = 0
flags = 2
pending = true
linked = false
post_pending = false
void_pending = false
pending_id = 0
timeout = 60
```

Transfer не найден

Копировать

```
local pkg = require("pkg/tigerbeetle")

local transfer, err, code = pkg.LookupTransfer("1")

print("transfer =", transfer)
print("err =", err)
print("code =", code)

if code == 404 then
    print("Transfer не найден")
end
```

Пример вывода

``` output
transfer = nil
err = transfer not found
code = 404
Transfer не найден
```

Счета

## GetBalance

Получает основные счетчики счета и рассчитывает balance = credits_posted - debits_posted.

[\#](#getbalance)

### Вызов

``` signature
local balance, err, code = pkg.GetBalance(accountId)
```

### Входящие параметры

| Параметр  | Тип    | Описание                |
|-----------|--------|-------------------------|
| accountId | string | Uint128 ID счета в HEX. |

### Результат

| Результат | Тип        | Описание                                                                                 |
|-----------|------------|------------------------------------------------------------------------------------------|
| balance   | table\|nil | Таблица { id, debits_pending, debits_posted, credits_pending, credits_posted, balance }. |
| err       | string     | "" при успехе; "account not found" если счет отсутствует.                                |
| code      | integer    | 0 при успехе, 404 если счет не найден.                                                   |

• balance может быть отрицательной строкой. Все суммы возвращаются строками.

### Примеры

Получить текущий баланс

Копировать

```
local pkg = require("pkg/tigerbeetle")

local data, err, code = pkg.GetBalance(accountId)

print("err =", err)
print("code =", code)

if data then
    print("id =", data.id)
    print("debits_pending =", data.debits_pending)
    print("debits_posted =", data.debits_posted)
    print("credits_pending =", data.credits_pending)
    print("credits_posted =", data.credits_posted)
    print("balance =", data.balance)
end
```

Пример вывода

``` output
err =
code = 0
id = 019d...
debits_pending = 0
debits_posted = 250
credits_pending = 0
credits_posted = 1000
balance = 750
```

Проверить знак баланса

Копировать

```
local pkg = require("pkg/tigerbeetle")

local data, err, code = pkg.GetBalance(accountId)

print("data =", data)
print("err =", err)
print("code =", code)

if data then
    local balanceNumber = tonumber(data.balance)

    print("balance string =", data.balance)
    print("balance number =", balanceNumber)

    if balanceNumber and balanceNumber < 0 then
        print("Баланс отрицательный")
    else
        print("Баланс не отрицательный")
    end
end
```

Пример вывода

``` output
data = table: ...
err =
code = 0
balance string = 750
balance number = 750
Баланс не отрицательный
```

Счета

## GetBalances

Пакетно получает балансы нескольких счетов одним вызовом TigerBeetle `LookupAccounts`.

[\#](#getbalances)

### Вызов

``` signature
local balances, err, code = pkg.GetBalances({ accountId1, accountId2, accountId3 })
```

### Входящие параметры

| Параметр        | Тип    | Описание                                                    |
|-----------------|--------|-------------------------------------------------------------|
| accountIds      | table  | Последовательный Lua-массив HEX ID счетов с индексами 1..N. |
| accountIds\[i\] | string | Uint128 ID счета в HEX-представлении.                       |

### Результат

| Результат | Тип            | Описание                                                                                                           |
|-----------|----------------|--------------------------------------------------------------------------------------------------------------------|
| balances  | table\[\]\|nil | Массив результатов в том же порядке, что входные ID.                                                               |
| err       | string         | Пустая строка при полном успехе. Если счет отсутствует — сообщение о первом отсутствующем ID.                      |
| code      | integer        | 0 при полном успехе; 404 если один или несколько счетов не найдены; другие коды при ошибке параметров или клиента. |

#### Поля каждого элемента balances

`index` `id` `found` `debits_pending` `debits_posted` `credits_pending` `credits_posted` `balance`

• Все суммы возвращаются строками, поэтому большие Uint128 значения не теряют точность в Lua.

• `balance = credits_posted - debits_posted` и может быть отрицательной строкой.

• Если счет не найден, элемент сохраняется с `found = false`, `index` и `id`.

• Если хотя бы один счет не найден, общий `code = 404`, но найденные балансы все равно возвращаются.

### Примеры

Получить балансы нескольких счетов

Копировать

```
local pkg = require("pkg/tigerbeetle")

local balances, err, code = pkg.GetBalances({
    accountId1,
    accountId2,
    accountId3
})

print("balances =", balances)
print("err =", err)
print("code =", code)

if balances then
    for i, item in ipairs(balances) do
        print("item =", i)
        print("index =", item.index)
        print("id =", item.id)
        print("found =", item.found)

        if item.found then
            print("debits_pending =", item.debits_pending)
            print("debits_posted =", item.debits_posted)
            print("credits_pending =", item.credits_pending)
            print("credits_posted =", item.credits_posted)
            print("balance =", item.balance)
        end
    end
end
```

Пример вывода

``` output
balances = table: ...
err =
code = 0
item = 1
index = 1
id = 019d...
found = true
debits_pending = 0
debits_posted = 250
credits_pending = 0
credits_posted = 1000
balance = 750
item = 2
index = 2
id = 019e...
found = true
debits_pending = 0
debits_posted = 100
credits_pending = 0
credits_posted = 500
balance = 400
```

Короткий вывод ID и баланса

Копировать

```
local pkg = require("pkg/tigerbeetle")

local balances, err, code = pkg.GetBalances({
    accountId1,
    accountId2
})

print("err =", err)
print("code =", code)

if balances then
    for _, item in ipairs(balances) do
        print(
            "id =", item.id,
            "found =", item.found,
            "balance =", item.balance
        )
    end
end
```

Пример вывода

``` output
err =
code = 0
id = 019d... found = true balance = 750
id = 019e... found = true balance = -50
```

Если один из счетов не найден

Копировать

```
local pkg = require("pkg/tigerbeetle")

local balances, err, code = pkg.GetBalances({
    accountId1,
    "1",
    accountId3
})

print("err =", err)
print("code =", code)

if balances then
    for _, item in ipairs(balances) do
        print(
            "index =", item.index,
            "id =", item.id,
            "found =", item.found,
            "balance =", item.balance
        )
    end
end

if code == 404 then
    print("Часть счетов не найдена")
end
```

Пример вывода

``` output
err = account 2 not found: 1
code = 404
index = 1 id = 019d... found = true balance = 750
index = 2 id = 1 found = false balance = nil
index = 3 id = 019f... found = true balance = 1250
Часть счетов не найдена
```

Flags

## AccountFlags

Формирует числовую битовую маску TigerBeetle AccountFlags из четырех параметров 0/1.

[\#](#accountflags)

### Вызов

``` signature
local flags = pkg.AccountFlags(linked, debitsMustNotExceedCredits, creditsMustNotExceedDebits, history)
```

### Входящие параметры

| Параметр                   | Тип     | Описание                                    |
|----------------------------|---------|---------------------------------------------|
| linked                     | integer | 0 = false, любое ненулевое значение = true. |
| debitsMustNotExceedCredits | integer | Запрет дебетам превышать кредиты.           |
| creditsMustNotExceedDebits | integer | Запрет кредитам превышать дебеты.           |
| history                    | integer | Включить историю балансов счета.            |

### Результат

| Результат | Тип     | Описание                      |
|-----------|---------|-------------------------------|
| flags     | integer | Готовая uint16 битовая маска. |

• Эта функция возвращает только одно значение и не возвращает err/code.

### Примеры

История счета

Копировать

```
local pkg = require("pkg/tigerbeetle")

local flags = pkg.AccountFlags(
    0,
    0,
    0,
    1
)

print("flags =", flags)
```

Пример вывода

``` output
flags = 8
```

Запрет дебета выше кредита

Копировать

```
local pkg = require("pkg/tigerbeetle")

local flags = pkg.AccountFlags(
    0, -- linked
    1, -- debitsMustNotExceedCredits
    0, -- creditsMustNotExceedDebits
    1  -- history
)

print("flags =", flags)

local id, _, _ = pkg.ID()
local result, err, code = pkg.CreateAccountEx(
    id,
    1,
    718,
    flags,
    "0",
    "0",
    0
)

print("result.id =", result and result.id)
print("result.status =", result and result.status)
print("err =", err)
print("code =", code)
```

Пример вывода

``` output
flags = 10
result.id = 019d...
result.status = AccountCreated
err =
code = 0
```

Linked account

Копировать

```
local pkg = require("pkg/tigerbeetle")

local flags = pkg.AccountFlags(
    1,
    0,
    0,
    0
)

print("flags =", flags)
```

Пример вывода

``` output
flags = 1
```

Flags

## TransferFlags

Формирует числовую битовую маску TigerBeetle TransferFlags из четырех параметров 0/1.

[\#](#transferflags)

### Вызов

``` signature
local flags = pkg.TransferFlags(linked, pending, postPendingTransfer, voidPendingTransfer)
```

### Входящие параметры

| Параметр            | Тип     | Описание                     |
|---------------------|---------|------------------------------|
| linked              | integer | Linked transfer.             |
| pending             | integer | Создание pending transfer.   |
| postPendingTransfer | integer | Завершение pending transfer. |
| voidPendingTransfer | integer | Отмена pending transfer.     |

### Результат

| Результат | Тип     | Описание                      |
|-----------|---------|-------------------------------|
| flags     | integer | Готовая uint16 битовая маска. |

• Каждый параметр трактуется как boolean: 0 = false, не 0 = true.

• Возвращается только flags, без err/code.

### Примеры

Pending transfer

Копировать

```
local pkg = require("pkg/tigerbeetle")

local flags = pkg.TransferFlags(
    0,
    1,
    0,
    0
)

print("flags =", flags)
```

Пример вывода

``` output
flags = 2
```

Post pending transfer

Копировать

```
local pkg = require("pkg/tigerbeetle")

local flags = pkg.TransferFlags(
    0,
    0,
    1,
    0
)

print("flags =", flags)
```

Пример вывода

``` output
flags = 4
```

Void pending transfer

Копировать

```
local pkg = require("pkg/tigerbeetle")

local flags = pkg.TransferFlags(
    0,
    0,
    0,
    1
)

print("flags =", flags)
```

Пример вывода

``` output
flags = 8
```

Справочник сформирован по текущей реализации модуля `pkg/tigerbeetle`.
