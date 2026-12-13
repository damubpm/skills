# Режим микросервиса DamuBPM

Тот же бинарник DamuBPM можно запустить как лёгкий HTTP-микросервис: он не подключается к базе, не поднимает интерфейс и все маршруты платформы, а выполняет один Lua-файл на каждый запрос. Подходит для шлюзов, прокси к внешним API, преобразования форматов — там, где база DamuBPM не нужна.

Справочник составлен по исходникам `kz.bapps/damu` (сборка 2.0.16): `web-*.go`, `restapi/routesMicroservices.go`, `restapi/MicroserviceRestApi.go`, `restapi/utils/luautils/microservices.go`.

## 1. Запуск

| Переменная | Обязательна | Значение |
|---|---|---|
| `DAMU_MICROSERVICE_LUA_FILE` | да | Путь к Lua-файлу. Если задана, сервер стартует в режиме микросервиса. Файл читается один раз при старте; после правки нужен перезапуск. Нет файла — паника при старте. |
| `DAMUCRM_SALT` | да | Проверяется до выбора режима; без неё сервер не стартует. |
| `OPENSHIFT_GO_IP`, `OPENSHIFT_GO_PORT` | да | Адрес и порт. |
| `DAMUCRM_MICROSERVICE_NO_PARALLEL` | нет | `1` — запрет параллельного выполнения (второй запрос получает `resultCode: "7"`, `Service already started`). |
| `DAMUCRM_VERBOSE_RESTAPI` | нет | `1` — писать тело POST в журнал. |
| `DAMU_MICROSERVICE_AUTOSTART_LUA_FILE` | — | Читается функцией `MicroserviceAutoLoads`, но эта функция нигде не вызывается: переменная сейчас ни на что не влияет. |

```bash
export DAMUCRM_SALT=…
export OPENSHIFT_GO_IP=0.0.0.0
export OPENSHIFT_GO_PORT=8081
export DAMU_MICROSERVICE_LUA_FILE=/opt/damu/gateway.lua
./damubpm
```

## 2. Маршруты

| Метод | Маршрут | Поведение |
|---|---|---|
| GET | `/restapi/microservice` | Выполняет Lua-файл. `request.input` — пустая строка, параметры — в `request.get`. Ответ: если `output` — таблица, она отдаётся JSON; иначе строкой. |
| POST | `/restapi/microservice?async=1` | Тело — JSON в `request.input`. Lua-файл выполняется в фоне, сразу возвращается `{"output":"ASYNC OK","resultText":"ASYNC OK","resultCode":"0","hasError":false}`. |
| POST | `/restapi/microservice` (без `async`) | **Не выполняет Lua-файл.** В текущем коде синхронный POST вызывает обработчик обычных REST-сервисов с пустым телом скрипта и без соединения с БД. Для синхронных вызовов использовать GET или доработать обработчик. |
| GET | `/restapi/test` | Тестовый обработчик. |

Других маршрутов (`/restapi/services/run`, `/static`, `/restapi/login` и т. д.) в этом режиме нет.

## 3. Lua-окружение

Регистрируется общий API (`RegisterAPI`) **без соединения с БД**:

- работают строковые, JSON/XML/YAML, HTTP (`HttpGet2`, `httpPost2`, `require("pkg/http")`), криптография, файлы, `WriteLog`, Kafka-продюсер;
- SQL-функции (`SqlQueryRow*`, `SqlQueryRows`, `Query`, `GetParamValue`, `Detail` и др.) обращаются к пустому соединению и завершаются ошибкой Lua;
- API бизнес-процессов (`BPMSStartProcess*`, `DML*`, `Upsert*`) и функции только для REST (`Login`, OTP) не регистрируются.

Входная переменная `request`:

| Поле | Значение |
|---|---|
| `input` | Разобранный JSON тела (POST) или `""` (GET). |
| `get` | Параметры строки запроса и формы `{имя = первое значение}`. |
| `header` | Заголовки `{имя = первое значение}`. |
| `host` | Заголовок Host. |
| `RemoteAddr` | Адрес клиента. |
| `user_id` | Всегда 0: пользователей в этом режиме нет. |
| `anonymous_session_id` | Идентификатор анонимной сессии. |
| `NTLM_DOMAIN`, `NTLM_USER`, `NTLM_HOST` | При `?sys_ntlm_req=1`. |

Выходные переменные — как у REST-сервиса: `output`, `http_response_code`, `header` (таблица заголовков ответа).

## 4. Пример

```lua
-- /opt/damu/gateway.lua
local unpack = unpack or table.unpack
local pkg = require("pkg/http")

local inn = request.get.inn or ""
if not RegexpCheck(inn, "^[0-9]{12}$") then
  http_response_code = 400
  output = { success = false, error = "inn: 12 цифр" }
  return
end

local body, err, code = pkg.get("https://api.example.kz/company/" .. inn, { Accept = "application/json" }, 20)
if code ~= 0 then
  http_response_code = 502
  output = { success = false, error = err }
  return
end

header = { ["Cache-Control"] = "max-age=60" }
output = { success = true, data = StringToJson(body) }
```

```bash
curl "http://127.0.0.1:8081/restapi/microservice?inn=123456789012"
```

## 5. Связанные справочники

- `damubpm_lua_contexts_guide.md` — сравнение с другими контекстами.
- `damubpm_restapi_lua_guide.md` — те же `output`, `http_response_code`, `header` в обычных REST-сервисах.
- `damubpm_environment_variables.md` — все переменные окружения.
