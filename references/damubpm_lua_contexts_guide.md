# Контексты выполнения Lua в DamuBPM

Lua-код платформы запускается из разных мест: REST-сервис, точка бизнес-процесса, крон, WebSocket, SOAP, автозагрузка, микросервис. В каждом месте свой набор функций и свои правила транзакции. Отсюда большинство «загадочных» ошибок: `SAVEPOINT can only be used in transaction blocks`, `unexpected transaction status idle`, `attempt to call a nil value (global 'BPMSStartProcess')`.

Справочник составлен по исходникам `kz.bapps/damu` (сборка 2.0.16): `restapi/utils/luautils/lua_api.go` (`RegisterAPI`), `bpmlua.go` (`RegisterBPMLUaAPI`), `serviceRestApi.go`, `bpmRestApi.go`, `soapRestAPI.go`, `ws/wsMsgToRoom.go`, `autoloads.go`, `MicroserviceRestApi.go`.

## 1. Три набора функций

| Набор | Где регистрируется | Что входит |
|---|---|---|
| Общий API | `RegisterAPI` | Все функции из `lua_api_quotes.md`, кроме двух наборов ниже, плюс `array`, модули `require("pkg/...")`, `dbrequire`. |
| API бизнес-процессов | `RegisterBPMLUaAPI` | `BPMSStartProcess`, `BPMSStartProcess2`, `BPMSRunManualTask`, `TerminateByInstanceId`, `DML`, `DMLI`, `Upsert`, `UpsertI`. |
| Только REST | `RunLuaServiceScript` | `Login`, `LoginAs`, `SendEmailOTP`, `CheckOTP` — им нужен HTTP-запрос и cookie-сессия. |

Лицензия только для чтения (флаг `R` в `DAMU_LICENSE`) убирает из общего API `SqlCall`, `SqlCallExtDb`, `SqlExec`, `SqlExec2`, `SqlExec3`, `SqlInsert`, а у процессов, запущенных через `BPMSStartProcess`, — весь API бизнес-процессов. Вызов отсутствующей функции даёт `attempt to call a nil value (global '…')`.

## 2. Таблица контекстов

| Контекст | Как запускается | Общий API | API БП | Только REST | Транзакция |
|---|---|---|---|---|---|
| REST-сервис | `/restapi/services/run/<code>` (GET, POST, PUT) | да | да | да | Если в `rest_services` есть колонка `is_transaction`, берётся она; иначе всегда в транзакции. Коммит после скрипта. |
| MCP-сервис | `/restapi/services/mcp/<code>` | да | да | да | `rest_services.is_transaction`, по умолчанию 1. |
| REST `?async=1` | тот же REST, ответ `ASYNC OK` сразу | да | да | да | Как у REST; скрипт выполняется в фоне с копией запроса. |
| Точка БП (scriptTask, условия, события) | `/restapi/bpms/start`, `runUserTaskBy*`, `BPMSStartProcess*` | да | да | нет | При старте — флаг `is_transaction` процесса; при продолжении задачи — флаг `is_transaction` точки. |
| Триггер сущности (`entityEvent` и др.) | `update_v_1_1`, `DML` | да | да | нет | Всегда с флагом транзакции (`true`). |
| Крон | таблица `crontab`, функция `Cron(...)` | да | да | нет | Только при `DAMU_CRON_TRANSACTION=1`: `Begin`, в конце `Commit`; при ошибке Lua — откат. Без переменной каждый оператор фиксируется сразу. |
| WebSocket-комната | сообщение в `/restapi/ws/ServeMsgToRoom/:room` при `DAMUCRM_SCRIPT_ON_WS_ROOM=1` | да | да | нет | Флаг транзакции — `DAMU_WSS_TRANSACTION=1`; без него работать как без транзакции. |
| SOAP | `/restapi/soap/:soap` | да | да | нет | Только при `DAMU_SOAP_TRANSACTION=1` (`Begin`, в конце фиксация или откат). |
| Автозагрузка | таблица `lua_autoloads` при старте сервера | да | да | нет | Только при `DAMU_AUTOLOAD_TRANSACTION=1` (`Begin`, в конце `Commit`). |
| Колбэк Kafka | `KafkaReaderCreate*`, `KafkaFetchCreate2` | да | да | нет | Как у скрипта, создавшего читателя; на каждое сообщение отдельная транзакция. |
| `RunParallel` и другие колбэки | функции общего API | да | да | нет | Как у вызывающего скрипта. |
| Lua-валидатор сущности | сохранение записи | да | нет | нет | Флаг транзакции не передаётся (`false`). |
| Хуки `pkg/frontend_delete_event`, `pkg/dml_error_event` | `DAMU_ENABLE_FRONTEND_DELETE_HOOK=1`, `DAMU_DML_ERROR_HOOK=1` | да | да | нет | Общий API без транзакции, API БП с флагом `true`. |
| Микросервис | `DAMU_MICROSERVICE_LUA_FILE`, `/restapi/microservice` | да, но без БД | нет | нет | Нет: соединения с БД нет, SQL-функции падают. |

## 3. Что значит «флаг транзакции»

Флаг передаётся в `RegisterAPI(l, o, isTransaction)` и в `DML`. Он не открывает транзакцию сам — её открывает (или нет) код контекста через `o.Begin()`. Флаг только говорит функциям, что транзакция есть:

- `DML`, `DMLI`, `Upsert`, `UpsertI` при флаге `true` ставят `SAVEPOINT` перед операцией и откатываются к нему при ошибке.
- `Commit()` / `Rollback()` / `BeginTransaction()` / `CommitTransaction()` работают с тем же соединением.

Если флаг `true`, а транзакция не открыта, `SAVEPOINT` падает: `SAVEPOINT can only be used in transaction blocks`. Типичный случай — крон без `DAMU_CRON_TRANSACTION=1` запускает `BPMSStartProcess` процесса с `is_transaction = 1`: процесс получает флаг `true`, а соединение крона работает без транзакции. Отсюда правило: импорт и другие транзакционные процессы из крона запускать через HTTP (`http.post` на `GetHTTPListenHostPort()` и REST-сервис), а не прямым `BPMSStartProcess`.

## 4. Commit и Rollback

- В крон-скрипте без `DAMU_CRON_TRANSACTION=1` платформа всё равно вызывает `Commit()` в конце. Явный `Commit()` в таком скрипте возвращает `unexpected transaction status idle`: данные уже записаны, ошибку можно игнорировать.
- В REST с транзакцией платформа коммитит после скрипта сама. Явный `Commit()` фиксирует сделанное раньше; дальнейшие изменения идут без транзакции, и `Rollback()` их уже не откатит.
- В скрипте точки БП `Commit()` и `Rollback()` не вызывать: экземпляр процесса сохраняет переменные в той же транзакции.
- `BPMSRunManualTask` при ошибке поиска задачи или проверки переменных вызывает `Rollback()` всей транзакции вызывающего скрипта.
- `BPMSStartProcess*` работает на том же соединении: всё, что сделал дочерний процесс, фиксируется или откатывается вместе с вызывающим скриптом.

## 5. Глобальные переменные по контекстам

| Контекст | Вход | Выход |
|---|---|---|
| REST, MCP | `request` (`input`, `input_raw`, `get`, `header`, `user_id`, `lang`, `method`, `host`, `RemoteAddr`, при `sys_ntlm_req=1` — `NTLM_DOMAIN`, `NTLM_USER`, `NTLM_HOST`); подробно — `damubpm_restapi_lua_guide.md` | `output`, `http_response_code`, `header` |
| Микросервис | `request` (`input`, `get`, `header`, `host`, `RemoteAddr`, `anonymous_session_id`, `user_id = 0`, NTLM-поля) | `output`, `http_response_code`, `header` |
| Точка БП | `var` (переменные экземпляра), `sys` (`user_id`, `instance_id` и др., см. `damubpm_bpm_lua_guide.md`) | изменённые `var.*`, выходные переменные точки |
| Крон | `input` (таблица из `Cron(...)` или `crontab`) | — |
| Колбэк Kafka | аргументы `cb(confString, offset, data, partition)` | — |
| Хук удаления | `tableName`, `id`, `user_id`, `x_real_ip` | — |
| Хук ошибки DML | `table_name`, `user_id`, `x_real_ip`, `error_text`, `value` | — |

## 6. Проверка в коде

```lua
-- Есть ли API бизнес-процессов в этом контексте
if BPMSStartProcess == nil then
  error("Скрипт должен выполняться в REST, БП или кроне, а не в микросервисе")
end

-- Есть ли только-REST функции
local canLogin = (Login ~= nil)
```

## 7. Связанные справочники

- `lua_api_quotes.md` — сигнатуры всех функций.
- `damubpm_lua_runtime_pitfalls.md` — урезанная стандартная библиотека, JSON, транзакции.
- `damubpm_bpm_lua_guide.md` — `var`, `sys`, запуск процессов.
- `damubpm_restapi_lua_guide.md` — REST-сервисы.
- `damubpm_environment_variables.md` — переменные `DAMU_*_TRANSACTION`, `CRONTAB_ENABLE`.
- `damubpm_microservice_guide.md` — режим микросервиса.
