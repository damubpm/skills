# Системные HTTP-маршруты DamuBPM

Все маршруты, которые регистрирует сервер (`restapi/routes.go`, сборка 2.0.16), с назначением и ссылками на подробные справочники. Пользовательские REST-сервисы на Lua живут под одним маршрутом `/restapi/services/run/<code>` — см. `damubpm_restapi_lua_guide.md`.

Сервер слушает `OPENSHIFT_GO_IP:OPENSHIFT_GO_PORT`. В режиме микросервиса (`DAMU_MICROSERVICE_LUA_FILE`) регистрируются только три маршрута — см. `damubpm_microservice_guide.md`.

## 1. Авторизация запросов

Пользователь запроса определяется в таком порядке:

| Способ | Как передать | Выключается |
|---|---|---|
| Cookie-сессия | после `POST /restapi/login` или `loginByToken` | — |
| Токен в заголовке | `Authorization: <токен>` (не `Basic`, не `NTLM`) | `DAMUCRM_DISABLE_TOKEN_LOGIN=1` |
| Basic | `Authorization: Basic base64(login:password)` | `DAMUCRM_DISABLE_PASSWORD_LOGIN=1` |
| Параметр | `?access_token=<токен>` | `DAMUCRM_DISABLE_TOKEN_LOGIN=1` |

Вход с внешних IP ограничивают `DAMU_ALLOW_INTERNET_AUTH`, `DAMU_ALLOW_INTERNET_AUTH_ROLES`, `DAMU_DENY_INTERNET_AUTH_ROLES` (см. `damubpm_environment_variables.md`).

## 2. Лицензия только для чтения

Если лицензия имеет флаг `R`, сервер **не регистрирует** маршруты записи и БП: `upload`, `update_v_1_1`, `update_prevalidate_v_1_1`, все `/restapi/bpms/*`, все `/ws/*` и `/restapi/ws/*`, `telegram/*`, `soap/*`, `acccls/pub/`, `dav/*`. Запросы к ним получают 404.

## 3. Вход, выход, язык

| Метод | Маршрут | Назначение |
|---|---|---|
| POST | `/restapi/login` | Вход по логину и паролю (JSON). Rate limit: 5 неверных за 15 мин с IP, 3 попытки за 5 с; блокировка (403) после `DAMU_LOGIN_LOG_FAIL_CNT_LOCK` неудач с того же IP за 15 мин (PostgreSQL, журнал входов включён). При `DAMU_2FA=email` первый ответ — 402 `{"result":"2fa","email":"m***@…"}` и письмо с кодом; повторный запрос с `otp` завершает вход. При `getToken` и `DAMU_LOGIN_GETTOKEN=1` выдаёт токен `auth_tokens` на 45 дней. Нет при `DAMUCRM_DISABLE_PASSWORD_LOGIN=1`. |
| GET | `/restapi/loginByToken/:token` | Вход по одноразовому токену `auth_tokens.sys$uuid` (многоразовому, если `reusable=1`), ответ — HTML-редирект на домашнюю страницу или `loginpage#invalidlogin…`. Не более 100 попыток за 5 мин с IP. Нет при `DAMUCRM_DISABLE_TOKEN_LOGIN=1`. |
| GET, POST | `/restapi/logout` | Выход. |
| GET | `/restapi/getlanguage` | Текущий язык сессии (по умолчанию `DAMU_DEFAULT_LANG` или `ru`). |
| POST | `/restapi/setLanguage` | Смена языка сессии. |
| GET | `/restapi/kerberos` | Вход по Kerberos (SPNEGO). Есть только при `DAMUCRM_KRBKEYTAB_PATH`. |
| GET | `/` | Редирект: авторизованному — на `static_root#homepage` (мобильному — `static_mobile_root`), иначе на `loginpage` (параметры домена). |

## 4. Данные

| Метод | Маршрут | Назначение | Подробно |
|---|---|---|---|
| GET | `/restapi/query/get` | Выполнение query (`?code=…` и параметры фильтров, страниц, сортировки). | `damubpm_query_guide.md` |
| GET | `/restapi/query2/:code` | То же, код query в пути. | `damubpm_query_guide.md` |
| GET | `/restapi/detail?id=<id>&code=<details.code>` | Датасеты detail (`details`/`detail_queries`) одной записи, JSON. Без авторизации — только если `details.is_public = 1`. Ошибка — 500 `{"error": …}`. | `damubpm_exp_templates_guide.md` (источник `detail`) |
| GET | `/restapi/list/simple/get?code=<entity>` | Простой список записей сущности по `entities.lookup_expr` (поиск `ilike`). Требует авторизации. В коде помечен на удаление — в новом коде использовать query. | — |
| POST | `/restapi/update_v_1_1` | Пакетный insert/update/delete записей сущностей с правами, валидациями и триггерами. Тело: `{"items":[{"table_name":"…","action":"insert","values":[{…}]}]}`; ответ: `error`, `error_text`, `items`, `last_insert_id`. | `damubpm_crud_jit_guide.md` |
| POST | `/restapi/update_prevalidate_v_1_1` | Та же проверка без записи (предварительная валидация формы). | `damubpm_crud_jit_guide.md` |
| POST | `/restapi/importStandartReference/` | Импорт справочника (стандартный формат). | — |
| POST | `/restapi/importAdvancedReference/` | Импорт справочника (расширенный формат). | — |
| POST | `/restapi/acccls/pub/` | Публикация классов старого бухучёта (`acc$*`). Для its_coa не нужен. | `damubpm_accounting_guide.md` |

## 5. Файлы

| Метод | Маршрут | Назначение | Подробно |
|---|---|---|---|
| POST | `/restapi/upload` | Загрузка файла (multipart). Без авторизации — 401, если не задан `DAMU_FILE_UPLOAD_ANONYMOUS=1`. | `damubpm_file_api_guide.md` |
| GET | `/restapi/getfile?…` | Выдача файла по коду. | `damubpm_file_api_guide.md` |
| GET | `/restapi/getfile2/:filename?…` | То же, имя файла в пути (для браузера и офисных программ). | `damubpm_file_api_guide.md` |
| PUT, GET, HEAD, COPY, MOVE, OPTIONS, DELETE, PROPFIND, LOCK, MKCOL | `/restapi/dav/:dir/:uuid/:filename` | WebDAV для редактирования файлов в офисных программах. Только при `DAMU_DAV_ENABLE=1`. | — |

## 6. Страницы, меню, интерфейс

| Метод | Маршрут | Назначение |
|---|---|---|
| GET | `/restapi/pages/get`, `/restapi/pages/getV2` | Описание страницы (старый формат). |
| GET | `/restapi/pagetemplate` | Шаблон страницы. |
| GET | `/restapi/pages/angular/template`, `/restapi/pages/angular/templateByCode` | Шаблон Angular/JIT-страницы по id или коду. |
| GET | `/restapi/widgettemplate`, `/restapi/widget/:code` | Шаблон и код виджета. |
| GET | `/restapi/menus/tree`, `tree_v2`, `tree_v3` | Дерево меню пользователя. |
| GET | `/restapi/translates/get` | Переводы интерфейса. |
| GET | `/cms/page/*`, `/cms/css/*`, `/cms/svg/*`, `/cms/js/*` | Публичная выдача CMS-страниц, CSS, SVG и JS из БД (например `/cms/js/gost-kz.js`). |
| GET | `/static/*`, `/static2/*` … `/static5/*` | Статика из одноимённых папок сервера. |

Подробно: `damubpm_page_generation_guide.md`, `damubpm_widget_developer_guide.md`, `page-menu.md`.

## 7. Бизнес-процессы

| Метод | Маршрут | Вход | Выход |
|---|---|---|---|
| POST, OPTIONS | `/restapi/bpms/start` | `{"processCode":"…","input":{…}}` | `{"ok":true,"instance":"<uuid>","task":"<uuid>","errorText":"","output":{},"instanceIsFinished":false}` |
| POST | `/restapi/bpms/runUserTaskByTask/` | `{"task":"<uuid>","input":{…}}` | `ok`, `errorVars`, `errorText`, `task`, `output`, `instance`, `instanceIsFinished` |
| POST, OPTIONS | `/restapi/bpms/runUserTaskByInstance` (и с `/` на конце) | экземпляр и данные user task | как выше |
| POST | `/restapi/bpms/runUserTask` | код точки user task и данные | как выше |
| POST | `/restapi/bpms/manualExecByInstance/` | экземпляр и данные manual task | как выше |
| GET | `/restapi/bpms/ShowUserTaskForm/:task` | UUID задачи | форма, переменные, шаги |
| GET | `/restapi/bpms/ShowUserTaskFormAngular/:task` | UUID задачи | Angular-форма user task |
| GET | `/restapi/bpms/ShowInstanceForm/:instance` | UUID экземпляра | форма экземпляра |
| GET | `/restapi/bpms/ShowInstanceAngularClass/:instance`, `/ShowInstanceAngularForm/:instance` | UUID экземпляра | Angular-класс и форма экземпляра |
| POST | `/restapi/bpms/publish` (и с `/`) | процесс | публикация процесса из редактора |

`instance` в ответах — UUID экземпляра, а не числовой `sys.instance_id`. Транзакция берётся из `is_transaction` процесса (старт) или точки (продолжение). Подробно: `damubpm_bpm_lua_guide.md`, `damubpm_user_task_guide.md`, `rest_api_damubpm_flutter_mobile.md`.

## 8. Пользовательские сервисы и интеграции

| Метод | Маршрут | Назначение | Подробно |
|---|---|---|---|
| GET, POST, PUT, OPTIONS | `/restapi/services/run/<code>` | Lua REST-сервис из `rest_services`. `?async=1` — запуск в фоне, ответ `ASYNC OK`. | `damubpm_restapi_lua_guide.md` |
| POST, PUT | `/restapi/services/mcp/<code>` | MCP-сервер (Streamable HTTP/SSE) на Lua-сервисе с `rest_services.mcp = 1`. Учитываются `only_auth`, `is_public`, роли `role_rest_services`. Запросы из браузера с чужим `Origin` отклоняются, кроме перечисленных в `DAMU_MCP_ALLOWED_ORIGINS`. | `damubpm_mcp_methods_guide.html` |
| GET, POST | `/restapi/soap/:soap` | SOAP-сервис на Lua (GET и POST обрабатываются разными функциями: описание и вызов). Транзакция — `DAMU_SOAP_TRANSACTION=1`. | `damubpm_lua_contexts_guide.md` |
| POST | `/restapi/telegram/webhook` | Вебхук Telegram-бота. | — |
| GET | `/restapi/telegram/resetwebhooks` | Переустановка вебхуков ботов. | — |

## 9. WebSocket

| Маршрут | Назначение |
|---|---|
| `/restapi/ws/ServeMsgToUser` | Сообщения конкретному пользователю (уведомления, `bp_progress`). |
| `/restapi/ws/ServeMsgToRoom/:room` | Сообщения комнате; при `DAMUCRM_SCRIPT_ON_WS_ROOM=1` на сообщение выполняется Lua. |
| `/restapi/ws/ServeAccountChat` | Чат. |
| `/ws/ServeMsgToUser`, `/ws/ServeMsgToRoom/:room`, `/ws/ServeAccountChat` | Устаревшие пути, те же обработчики. |

Подробно: `damubpm_websocket_guide.md`, `damubpm_bp_progress_guide.md`.

## 10. Служебные маршруты

| Маршрут | Назначение | Внимание |
|---|---|---|
| `GET /debug/pprof/*` | Профилирование Go (`/cmdline`, `/profile`, `/symbol`, `/mem`, индекс). | **Без авторизации.** Закрывать на прокси (nginx `location /debug/ { deny all; }`). |
| `GET /gc` | Принудительная сборка мусора, ответ `GC OK`. | **Без авторизации.** Закрывать на прокси. |

## 11. Чего нет среди маршрутов

- `/restapi/microservice` и `/restapi/test` — только в режиме микросервиса.
- `/update_v_1_1` без префикса `/restapi` не существует: правильный путь — `/restapi/update_v_1_1`.
- `/restapi/BPMCreateInstance`, `/restapi/ExportEntity*`, `/restapi/generateddl`, `/auth/*` — удалены (в коде закомментированы).
