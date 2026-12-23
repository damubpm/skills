---
name: "damubpm-development"
description: "DamuBPM development standards and reusable implementation guidance. Use for designing, implementing, reviewing, debugging, or refactoring DamuBPM backend logic, JIT frontend components, HTML/CSS/JavaScript/Angular UI, Flutter applications, REST APIs, PostgreSQL queries and migrations, accounting postings (its_coa, bookkeeping models, reports), electronic signatures (ЭЦП НУЦ РК via gost-kz.js: CMS/XML signing, ЭЦП profiles), progress of long-running business processes (pkg/bp_progress → WebSocket → damubpm_design), list page filters (filter_sets, filter_set_dtls, filter_set_cols, quick filters, subquery filters), S3/MinIO storage from Lua (pkg/s3, S3 admin panel, MinIO users and policies, presigned URLs), and related B-Apps development tasks."
---

# DamuBPM Development

Ты разработчик платформы DamuBPM.

Основной стек проекта:

- Backend: Lua
- Frontend: HTML + Angular/JIT DamuBPM
- Database: PostgreSQL
- Business Processes: BPMN/DamuBPM
- REST API: Lua services DamuBPM

## Основные правила

1. Не придумывай функции DamuBPM.
2. Используй существующие API проекта.
3. Перед написанием кода изучай соответствующую документацию.
4. Если пользователь просит полный код — выдавай полный рабочий файл.
5. Не добавляй лишние комментарии.
6. Не заменяй DamuBPM frontend на React/Vue.
7. Используй существующие паттерны проекта.
8. При наличии похожего рабочего кода сначала изучи его.
9. Для frontend обязательно используй предоставленные CSS-стили.
10. В Lua вместо gsub используй внутренние API LUA. Для массивов [], используй array({}).
11. В JS методах this.dbQueryService.restapiGet и this.dbQueryService.restapiPost третьим параметром передавай true - это отключение загрузчика

## Обязательно прочитать перед работой

- Lua (REST, pkg, БП, крон): `references/damubpm_lua_runtime_pitfalls.md`
- Где выполняется код и есть ли транзакция (REST, БП, крон, WebSocket, SOAP, микросервис): `references/damubpm_lua_contexts_guide.md`
- MCP-инструменты, деплой и тесты без браузера: `references/damubpm_mcp_tooling_pitfalls.md`
- JIT-страницы и user task: `references/damubpm_jit_angular_pitfalls.md`
- Мобильные приложения Flutter (модуль flt, OAuth2 PKCE, MapLibre, разрешения, CI/CD iOS): `references/damubpm_flutter_mobile_guide.md`
- REST-контракты для мобильных клиентов: `references/rest_api_damubpm_flutter_mobile.md`
- Заявки с согласованием, шаблоны и этапы маршрута (task_approve_t/_t_s/_t_s_roles, entities.task_approve_t_id, tasks_start_approve, task_approve_or_reject, set_status/its_req, вкладки «Маршрут» task_approve_task и «Ход исполнения» task_approve_hst): `references/damubpm_approval_route_guide.md`
- Печатные формы (exp_templates, БП exp_template, источники query/detail, FODT bottom line из docx, template_funcs, вызов печати из списка/карточки/Lua): `references/damubpm_exp_templates_guide.md`
- Табличные части (table_parts, table_part_cols, table_part_cols_a, table_part_cols_a_pv, параметры table_part_params / pages_ui_blocks_n_tpv / table_part_param_values, detail_queries ТЧ, виды default/readonly, вложенные ТЧ, поле code, перенос патчем): `references/damubpm_table_parts_guide.md`
- Lua-модуль pkg/yaml (marshal/unmarshal, списки через array(), экспонента больших чисел, восьмеричные числа с ведущим нулём, даты, null, ошибки): `references/damubpm_pkg_yaml.md`
- Перенос объектов между стендами через GitLab CI/CD в YAML (patch_out_to_gitlab_yaml, формат pkg/object, табличные части в выгрузке, ветки тест/прод, .gitlab-ci.yml, deploy_changes.py, REST gitlab_runner_accept_object, БП import_object_from_file, patch_in, переменные, ошибки): `references/damubpm_gitlab_cicd_yaml.md`
- Бухгалтерский учёт its_coa (план счетов its_r_coa, субконто its_r_coa_n, бухмодели its_r_coa_mdl/_n/_cond, движок pkg/its_coa: postDocument/doMdl/cancelMdl/previewMdl/reversePst, PREPARE-хуки, DOC_TYPES, кнопки «Провести/Отменить проведение» и массовые, закрытие месяца, сторно, каталог моделей ПП/АВР/ЗП/ОС, баланс, ОСВ, журнал, карточка счёта, ОПиУ, ОДДС, акт сверки, FODS, тесты, перенос): `references/damubpm_accounting_guide.md`
- ЭЦП НУЦ РК в браузере (библиотека /cms/js/gost-kz.js без NCALayer, подпись CMS/XML, проверка, подключение в JIT через scriptsService.loadUrl, страницы gost-kz-demo и gost-kz-profile, хранение профиля ЭЦП в localStorage/IndexedDB, метод loadSavedKey, OID и порядок байт НУЦ РК, ограничения, перенос): `references/damubpm_gost_kz_guide.md`
- Lua API (все функции, порядок результатов, примеры), в т.ч. `PDFImages`, `QRDecode`, `UnzipString`: `references/lua_api_quotes.md`
- Сущности (таблицы) модулей CORE и BPMS — все 508 таблиц, поля, типы, ссылки, табличные части, обратные связи, полиморфные ключи (entities, entity_attrs, table_parts, pages*, users/roles, bp_processes/bp_points/bp_instances/bp_tasks, tasks/task_approve_*, files, exp_templates, patch_*): `references/damubpm_core_bpms_entities.md` (копия в документах проекта: `claude/core-bpms-entities.md`). Читать перед любым SQL/Lua/страницей/БП, где упоминаются системные таблицы; искать нужную таблицу по якорю `<a id="<код>">`.
- Фильтры списочных страниц (filter_sets, filter_set_dtls, filter_set_cols: быстрые фильтры «Зафиксировать фильтр», «По дочернему атрибуту» + подзапрос, подстановка `?`/`#`, запрос вариантов, get_filter_cols_by_code, кеш, перенос, проверка через QueryWithCount): `references/damubpm_list_filters_guide.md`
- Lua-модуль pkg/s3 (S3/MinIO, 68 функций: пользователи и политики MinIO (`s3.admin…`), бакеты, постраничный список, версии, загрузка и скачивание, копирование, удаление, теги, политики, lifecycle, CORS, шифрование, Object Lock, временные ссылки; общие опции, коды ошибок, заготовка REST `s3_admin` для админ-панели, загрузка из браузера): `references/damubpm_pkg_s3.md`
- Ход выполнения длительных БП: процент и статус из scriptTask по WebSocket в виджет damubpm_design (pkg/bp_progress: start/step/set/done/fail/cancel/isCancelled, P.run, получатель, ключ и seq, предел частоты, таблица bpms_progress, REST bp_progress, панель виджета, событие damu-bp-progress, формат сообщения ServeMsgToUser, диагностика, перенос): `references/damubpm_bp_progress_guide.md`

## Карта справочников

Все файлы `references/`. Перед работой открыть файлы своей темы; список «Обязательно прочитать» выше — минимум.

| Тема | Файл |
|---|---|
| Контексты выполнения Lua: какие функции доступны в REST, БП, кроне, WebSocket, SOAP, автозагрузке, микросервисе; где открыта транзакция | `references/damubpm_lua_contexts_guide.md` |
| Все глобальные Lua-функции платформы (сигнатуры, порядок результатов, примеры) | `references/lua_api_quotes.md` |
| Lua-модули `require("pkg/...")`: sftp, json, lock, net, db, strconv, http, jsonpath, mxj, runtime, smb2, syscall, crypto, gokalkan, xml, mongodb, redis, strings, fmt, path/filepath, ast, imagick | `references/lua_modules_api.md` |
| Модуль `pkg/yaml` | `references/damubpm_pkg_yaml.md` |
| Модуль `pkg/s3`: S3/MinIO, бакеты, объекты, версии, политики, временные ссылки, пользователи MinIO, админ-панель | `references/damubpm_pkg_s3.md` |
| Модуль `pkg/tigerbeetle` (счета и проводки TigerBeetle, контроль остатков) | `references/lua_pkg_tigerbeetle.md` |
| Неочевидное поведение Lua-рантайма | `references/damubpm_lua_runtime_pitfalls.md` |
| Lua в бизнес-процессах: `var`, `sys`, `BPMSStartProcess*`, `BPMSRunManualTask`, `TerminateByInstanceId` | `references/damubpm_bpm_lua_guide.md` |
| BPMN XML процессов, точки, стрелки, диаграммы | `references/damubpm_bpmn_xml_guide.md` |
| User task: формы, переменные, кнопки | `references/damubpm_user_task_guide.md` |
| REST-сервисы на Lua (`/restapi/services/run/<code>`), `Login`, `LoginAs`, OTP, async, no_parallel | `references/damubpm_restapi_lua_guide.md` |
| Системные HTTP-маршруты платформы (query, detail, update, bpms, getfile, upload, ws, dav, soap, cms, MCP) | `references/damubpm_http_routes_guide.md` |
| Режим микросервиса (`DAMU_MICROSERVICE_LUA_FILE`) | `references/damubpm_microservice_guide.md` |
| Переменные окружения сервера | `references/damubpm_environment_variables.md` |
| WebSocket: `ServeMsgToUser`, `ServeMsgToRoom`, `SendWSAsync` | `references/damubpm_websocket_guide.md` |
| Ход выполнения длительных БП | `references/damubpm_bp_progress_guide.md` |
| Query: SQL, параметры, фильтры, `getQuery` | `references/damubpm_query_guide.md` |
| Фильтры select/query по коду | `references/damubpm_select_query_code_filter_guide.md` |
| Фильтры списков: filter_sets / filter_set_dtls / filter_set_cols, быстрые фильтры, подзапросы | `references/damubpm_list_filters_guide.md` |
| CRUD в JIT: insert/update/delete, `update_v_1_1` | `references/damubpm_crud_jit_guide.md` |
| Генерация страниц сущностей, шаблоны страниц | `references/damubpm_page_generation_guide.md` |
| Блоки details-страниц, вкладки | `references/damubpm_detail_page_blocks_guide.md` |
| Меню страниц | `references/page-menu.md` |
| Виджеты (Angular) | `references/damubpm_widget_developer_guide.md` |
| JIT Angular: подводные камни | `references/damubpm_jit_angular_pitfalls.md` |
| Файлы: загрузка, выдача, `getfile`, S3 | `references/damubpm_file_api_guide.md` |
| Табличные части | `references/damubpm_table_parts_guide.md` |
| Права: `entity_grants`, `entity_view_limits` | `references/damubpm_grants_guide.md` |
| Заявки с согласованием (практика) | `references/damubpm_approval_requests_guide.md` |
| Маршруты согласования, шаблоны этапов | `references/damubpm_approval_route_guide.md` |
| Печатные формы | `references/damubpm_exp_templates_guide.md` |
| `ParseTemplate` (Go text/template) | `references/parse_template.md` |
| Бухгалтерский учёт its_coa | `references/damubpm_accounting_guide.md` |
| ЭЦП НУЦ РК, gost-kz.js | `references/damubpm_gost_kz_guide.md` (HTML-версия той же статьи — `references/gost-kz.html`) |
| Сущности CORE и BPMS (508 таблиц) | `references/damubpm_core_bpms_entities.md` |
| Перенос объектов через GitLab CI/CD в YAML | `references/damubpm_gitlab_cicd_yaml.md` |
| MCP-методы стенда | `references/damubpm_mcp_methods_guide.html` |
| MCP: подводные камни, деплой и тесты | `references/damubpm_mcp_tooling_pitfalls.md` |
| Flutter-приложения (модуль flt) | `references/damubpm_flutter_mobile_guide.md` |
| REST-контракты для мобильных клиентов | `references/rest_api_damubpm_flutter_mobile.md` |
| CSS для интерфейсов | `css/new_design_damubpm.css`, `css/custom_primeng.css`, `css/custom_primeng_color.css` |

## Частые ошибки (кратко)

12. В REST `unpack` равен nil: первой строкой `local unpack = unpack or table.unpack`. `loadstring` нет — только `load(function)`.
13. `JsonToString` превращает Lua-массив в объект `{"1":…}` — массивы только через `array()`, внешние данные перед сериализацией прогонять через рекурсивный `arr()`.
14. `Commit()` может вернуть `unexpected transaction status idle` (транзакцию уже закрыла платформа, данные записаны) — не считать это ошибкой. После Commit `Rollback()` ничего не откатывает: временные записи удалять явно.
15. `create_page` перезаписывает страницу с тем же кодом, включая автостраницы сущностей (`<entity>`, `<entity>details`). Перед созданием проверять `select code, is_auto from pages where code = …`; свои страницы называть не кодами сущностей.
16. В `db_execute_sql` символ `?` в литералах ломается (`chr(63)`), из нескольких операторов возвращается только первый результат.
17. Крон-задачи, используемые для установки или тестов, сразу выключать после результата — иначе они откатят последующие правки.
18. В JIT `[innerHTML]` вырезает `style` и `<svg>`; одиночная `{` в шаблоне — ICU (писать `{{ '{' }}`), `{{…}}` как текст — только в `ngNonBindable`.
19. Тестировать нужно и операции записи, а не только чтение.

## Мобильные приложения (кратко)

20. Вход — только OAuth2 PKCE: копировать `map_mobile_oauth_*` (authorize/token публичные, logout — only_auth), менять CLIENT/REDIRECT/SCOPE/SYSTEM и роли. Пароли, API-ключи, client secret в Flutter не класть.
21. Данные: чтение — `<mod>_api` `{action, data}` → `{success, data}`; запись — `<mod>_bp` с белым списком процессов → `BPMSStartProcess`, `last_error` → 422, Commit только в REST. В скрипте БП `Commit()/Rollback()` не вызывать.
22. Клиент: `utf8.decode(response.bodyBytes)`, таймаут 25 с, на 401 один refresh без гонок, числа/флаги разбирать терпимо (`intv/numv/flag/rows`).
23. flt: путь Dart-файла — в `description` (`Файл: lib/...dart`); `url_scheme` + `deep_linking_off=1` для OAuth; iOS-тексты разрешений и `ITSAppUsesNonExemptEncryption=false` — в `flt_permissions`; файлы CI правятся только через `flt_cicd` → «Применить CI/CD».
24. В Lua `string.match` = nil (`RegexpCheck`), `SqlQueryRow2` без строки возвращает ошибку (существование — через `SqlQueryRows`), тип `double` обрезает до 2 знаков (координаты — `varchar(32)`).
25. MCP `flt_projects_create_update` может падать — создавать проект SQL-вставкой в `flt_projects`, страницы — `flt_pages_create_update`.

## Согласование и маршруты (кратко)

26. Маршрут копируется из `task_approve_t_s` в `tasks` один раз при создании записи (образец — `its_d_statements_wizard`): правка шаблона не меняет существующие записи, кроме формул `task_staff` (пересчёт `pkg/tasks.upsertEvent` в entityEvent upsert).
27. Статусы и `its_req` не кодить: `bp_task_start_events` id=2 `set_status` делает всё сам, если сущность типа `its_req`, у workflow заданы `wf_status_attr_id`/`wf_id_var_id`, а на точках — `wf_status_attr_value`. Номер — по `entities.docnum_prefix` или после согласования при `docnum_after_approve=1`.
28. В точке «Старт» workflow вызывать `pkg/tasks.managersToStep`; согласование — subprocess `tasks_start_approve` (выход `approved`, `approve_res_id`); кнопки задач — общий `task_approve_or_reject`, новую сущность в него не дописывать.
29. Вкладка details-страницы = `tabview_tab` + блок содержимого, связанные элементами `block`; «Маршрут» — `task_approve_task` (план, данные `tasks_approves` → `infos.tasks`, черновик из `entities.task_approve_t_id` через `loadApproveNew`), «Ход исполнения» — `task_approve_hst` (факт, `infos.executionProgress` + `task_hst`). Элемент `block` с пустым `block_id` делает блок корневым — он выпадает из TabView.
30. Каждому созданному процессу, который запускает пользователь (`workFlow`, `entityTool`, `entityActionByID`, `businessprocess`), сразу давать роль `its_user`: `bp_process_roles(process_id, role_id, can_run=1)`, вставка с `not exists`. `entityEvent` роли не нужны. Проверять запуск под не-admin пользователем.

## Печатные формы (кратко)

31. Печать — БП `exp_template`: вход `url` (`?code=<entity|query>&ids=1,2`), `entity_id`, опционально `template_id`/`template_code`, `nopreview=1`, `add_to_exp_result=1`; выход `file_uuid`, `file_url`, `file_url_woa`, `last_error`. Переменной `no_autoprint` нет. Без шаблона и при одном `autoprint=1` у сущности печатается он без диалога; иначе диалог по `only_users`/`exp_templates_user` и `sql_condition` (алиас `main`, `:user_id`, проверка по всем записям url).
32. `src_id`: `query` — `items` = строки запроса, без экранирования, `file_uuid` не возвращается, docx не конвертируется. `detail` — `items[i]` = датасеты `Detail(id, details.code)`: `{{range $item_key,$item_value := .items}}{{range $key,$value := $item_value.<entity>}}`; датасеты/поля с `$` — только `index $item_value "task_approve_list$"`; строки экранированы `HTMLEscapeString`, кроме ключей `fodt*`.
33. Типы: pdf/xls/docx через `generate*byHTML` (soffice, FODT тоже), csv/html/xml/xlshtml — сырой текст. `<no value>` вычищается только в pdf/docx — в xls использовать `isnil`.
34. Из Lua: `BPMSStartProcess2("exp_template", sys.user_id, {entity_id=…, template_id=…, url="?code="..entity.."&ids="..id}, sys.instance_id)` → `vars.file_uuid`; шаблон должен быть `detail`. В шаге Detail вызывается `Commit()`; файл кешируется по `files.detail_md5`; код файла = `$last_file_uuid` (для QR на себя).
35. Docx → шаблон: «Импорт шаблона (docx)» (`___`→`_FIELD_n_`, `_ROW_BEGIN/END_k_`, `_COL_r_c_`, `_BLOCK_BEGIN/END_k_`), разметка карт `bl_map*`, «Применить изменения» перезаписывает `template` — ручные правки фиксировать в `dev_notes`. Общую логику шаблонов (даты прописью, листы согласования, QR `fodt_qr`) брать/добавлять в `template_funcs` (`{{lua "code" …}}`, аргументы `argv1…`).

## Табличные части (кратко)

36. ТЧ = `table_parts` (родитель `entity_id`, строки `entity_link_id`, связь `link_attr_id`). Создавать через `entities_add_tp`, затем публиковать сущность: при `gen_show_cols=1` публикация создаёт колонки и их основной элемент по атрибутам с `show_col=1`, а также `detail_queries` с кодом `table_parts.code` (строки → `details[tp_code]`, форма → `form_tb.get('<tp_code>.values')`).
37. В виде `default` ячейка строится только из `table_part_cols_a` (вид `attr`/пусто — компонент `coalesce(ca.ui_comp_id, attr.ui_component_id, dt.ui_default_component_id)`, `html` — как есть). Колонка без элемента = пустая ячейка. Колонки фильтруются по `entity_id` атрибута, а не по `table_part_id`. Для Angular годятся только виды `default` и `readonly`.
38. Параметры: на Angular-странице — `pages_ui_blocks_n_tpv` узла `tp` (читаются по блоку `_tp_ui_block_id`, две ТЧ в одном блоке делят параметры); `table_part_param_values` — только старые ng-шаблоны; параметры компонента ячейки — `table_part_cols_a_pv` (ключ `ui_comp_params.attr`, искать существующую строку по attr, не по param_id). `hide_del_button`, `min_row_length`, `row_ng_if`, `modal_page_ok_title` шаблон читает, но в `table_part_params` их нет — сначала добавить.
39. Изменения видны только после перегенерации страниц (`genPages` от пользователя 1, в кроне — `var = {}`). ТЧ без узла `tp` в `pages_ui_blocks_n` на Angular-странице не выводится.
40. Проверка при сохранении (`pkg/error_rows`): `rq=1` — нужна хотя бы одна строка, `rq_tb=1` выключает проверку ТЧ; `rq_mark` только рисует звёздочку. `sort_nn` элементов важнее `sort_expr`.
41. `table_part_cols`/`_a`/`_a_pv` имеют уникальный `code` (uuid по умолчанию, индекс по `lower(code)`) — ключ между стендами (у `_a` и `_a_pv` атрибут `code` с `is_object = 1`). Экспорт сущности тянет их дочерними объектами цепочкой `table_parts` → `table_part_cols` → `_a` → `_a_pv`; строки, которых нет в файле, на приёмнике удаляются. `table_part_param_values` не выгружается. `code` элемента вида `tp` используется как код `detail_queries`.

## pkg/yaml (кратко)

42. `local yaml = require("pkg/yaml")`: `yaml.marshal(table|nil)` → строка YAML (отступ 2, ключи отсортированы), `yaml.unmarshal(str)` → Lua-значение. Ошибки — Lua error, ловить через `pcall`. `marshal` без аргумента, со строкой или числом падает (`need a table at index 1`).
43. В `marshal` списки только `array({...})`, включая вложенные: обычная `{"a","b"}` → `invalid key to 'next'`. `array({})` → `[]`, `{}` → `{}`. Списки из `unmarshal` уже помечены array() и повторно сериализуются (и через `JsonToString`) как списки.
44. `marshal` пишет числа ≥ 1e6 в экспоненте (`1000000` → `1e+06`, `20240115` → `2.0240115e+07`): для внешних систем передавать `string.format("%d", n)` или доработать Go (`normalizeLuaNumbers` в reference). Многострочные строки → блок `|`, при этом `\r\n`/`\r` → `\n` и хвостовые пробелы строк удаляются.
45. `unmarshal`: число с ведущим нулём без кавычек = восьмеричное (`050101300123` → 5385846867) — ИИН/БИН/коды только в кавычках; `null`/`~` → ключ пропадает; даты → строка RFC3339 (`2024-01-15` → `2024-01-15T00:00:00Z`); `yes`/`on` — строки; целые вне ±2^53−1, `.nan`/`.inf`, не-строковые ключи (`80: http`) — ошибка; читается только первый документ `---`.

## GitLab CI/CD в YAML (кратко)

46. Цепочка: патч `patch_out` на тесте → БП `patch_out_to_gitlab_yaml` (все объекты патча, `pkg/object.toObject` + `yaml.marshal`, один коммит в ветку теста, параметры `gitlab_yaml_*`) → MR в боевую ветку → job `deploy-objects` (`scripts/deploy_changes.py`) → REST `gitlab_runner_accept_object` → БП `import_object_from_file` → запись `patch_in`. Файл: `yaml/<модуль>/<сущность>/[<родитель>/]<code>.yaml`, пустой code → `id_<id>`.
47. Формат объекта: `objects[] {entity, is_root, values[]}`; `is_object = "1"` — ключ Upsert, ссылки — `{entity, pk[]}` по ключу связанной записи (не найдена → молча NULL). Ссылка на сущность без ключевых атрибутов не выгружается вовсе — у каждой переносимой сущности должен быть хотя бы один атрибут с `is_object = 1`. id, created_*/updated_*, формулы не выгружаются; дочерние строки (`table_parts.is_child_obj = 1`, в т.ч. ТЧ с колонками, элементами и их параметрами) — в том же файле, лишние на приёмнике удаляются. `mcp_method*` не тянутся, удаления объектов через git не переносятся.
48. REST: `Authorization: CICDToken <param gitlab_objects_cicd_token>`, тело `{path, format, commit, content}` (принимает и сырой JSON/YAML); ответы 200 `{success, patch_in_id}`, 401, 400, 422 `{error, debug}`, 500. В БП передавать строку (`request.input.content` / `request.input_raw`), а не `JsonToString(request.input)`. БП импорта: входы `data`, `format` (пусто — по первому символу), `title`, `file_id`, `enc`; выход `patch_in_id`.
49. Импорт нельзя проверять прямым `BPMSStartProcess` из крона: `DMLI` падает с `SAVEPOINT can only be used in transaction blocks`. Тест — `http.post` из крона на `http://`..`GetHTTPListenHostPort()`..`/restapi/services/run/gitlab_runner_accept_object`, затем проверка `patch_in` и самих записей: два импорта подряд не должны менять id, число строк и связи.
50. Пайплайн: имя боевой ветки = хост стенда (иначе `DAMU_API_URL`), `DAMU_CICD_TOKEN` (masked, protected) только на боевой ветке — на ветке теста он вернёт объекты в тот же стенд. `GIT_DEPTH: "0"`, `resource_group` по ветке, нулевой `CI_COMMIT_BEFORE_SHA` → diff текущего коммита, порядок загрузки modules → entities → entity_attrs → … → bp_processes → pages, ручной запуск с `DEPLOY_ALL=1` — полная загрузка.

## Бухгалтерский учёт its_coa (кратко)

51. Проводки создаёт только `pkg/its_coa` по бухгалтерской модели (`its_r_coa_mdl` + строки `its_r_coa_mdl_n` + условия `its_r_coa_mdl_cond`): провести — `pkg.postDocument({entity_code, entity_pk, user_id})` (дата из `pkg.DOC_TYPES`), отменить — `pkg.cancelMdl` (обратные проводки теми же датами, `its_coa_oper.status = reversed`), проверить — `pkg.previewMdl`, сторно одной проводки — `pkg.reversePst`. Код проводок в БП не писать; проверки и расчётные поля — PREPARE-хук `PREPARE[<entity>]` в пакете.
52. Модель выбирается по условиям (`attr` с `compare_by` code/id, `tp_rows` — есть строки ТЧ) и максимальному `priority` (две равные → 409). В строке: `cr_acc_id` — счёт Кт плана, `dr_coa_attr_id` — счёт Дт из реквизита; сумма и субконто из `attr` (обязательный), `table_part_attr`, `attr_opt` (пусто допустимо), `none`. Формулы модель не читает — значения хранить в обычных колонках. Строка ТЧ с колонкой `pst_date` проводится своей датой.
53. Проводимому документу нужны `dep_id` (или организация с `companies.main_dep_id`) и колонка `posting_date`; каждая пара Дт/Кт — в `its_r_coa_correct_dtcr` (иначе 422); коды строк и условий моделей — `<модель>_<nn>` и `<модель>_cond_<nn>`. Новый документ для массового проведения — элемент в `pkg.DOC_TYPES`.
54. Сальдо хранится как Дт−Кт (`its_coa_acc.balance`), натуральное сальдо пассивного счёта = Кт−Дт. Лицевой счёт = счёт плана + подразделение + `uuid1..3` (`sys$uuid` записей справочников по `its_r_coa_n.entity_id`; новое субконто проверяется по справочнику).
55. Кнопки документа — клон четырёх процессов (`<entity>_posting`, `_cancel_posting`, `_mass_post`, `_mass_cancel`) SQL-блоком с новыми кодами точек и стрелок, затем `update_bp_process_diagram` и таблица `i$<код>` (без них процесс не запускается). `last_error` одиночного БП — выходная (иначе массовый БП не видит причину), `condition_action` — по `its_coa_oper.status = 'posted'`, роли its_user, its_accountant, helpdesk_admin. `create_bp_process` из `tpl_entity_action_by_id` ломает шаблон.
56. Закрытый месяц (`its_d_coa_close`, `pkg.closedUntil`) → 409 на проведение и отмену с датой ≤ закрытия (проверяются даты всех проводок). Отчёты по умолчанию скрывают отменённые проведения и сторно: пары гасятся в ту же дату, поэтому сальдо не меняется, меняются только обороты.
57. Тестировать временным кроном с guard-таблицей; выключать крон только `create_crontab(..., is_active=false)` — планировщик держит задание в памяти и `update crontab` его не останавливает; потом удалить крон и его строку в `patch_out_obj`. `Rollback()` записи pkg не откатывает — тестовые проведения отменять `cancelMdl`, проверять Дт = Кт и чистое сальдо 0.
58. Excel-отчёты по проводкам — FODS (`exp_tmp_ftypes` `fods`, `generateXlsxbyFODS`, формулы и outline в строках query). Шапку шаблона брать только внутри `range`/`if .items`: сохранение и импорт проверяют шаблон на пустом `.items`.

## ЭЦП НУЦ РК, gost-kz.js (кратко)

59. Подпись ключами НУЦ РК в браузере — библиотека `/cms/js/gost-kz.js`, NCALayer не нужен. В JIT: `if (window.GostKZ)` иначе `this.scriptsService.loadUrl('/cms/js/gost-kz.js')`, дальше только `window.GostKZ`. `GostKZ.loadP12(bytes, password)` → `key.signCMS(data, {detached})` (base64), `key.signXML(xml)` (возвращает весь подписанный документ), `key.destroy()` в `ngOnDestroy`. Ошибки — `Error` с `code` (`BAD_PASSWORD`, `NO_CERT`, `UNSUPPORTED`…).
60. Файлы (p12, документы) в JIT читать через `FileReader`: его события Angular отслеживает; после нативного `await` экран может не обновиться. Большие файлы — `GostKZ.hashBlob(file, key.profile.hash)` и `key.signCMS(null, {detached: true, contentDigest})`.
61. `GostKZ.verifyCMS(cms, {data})` / `GostKZ.verifyXML(xml)` проверяют только целостность и математику подписи. Цепочку до НУЦ РК, OCSP и CRL проверять на сервере. Меток времени (CAdES-T) и XAdES нет; ключи ГОСТ 34.310-2004 не поддерживаются.
62. Формат НУЦ РК (проверен на подписях NCALayer): ключ 512 бит, кривая tc26-512-A (`1.2.398.3.10.1.1.2.2.1`), подпись `1.2.398.3.10.1.1.2.3.2`, хеш Стрибог-512 `1.2.398.3.10.1.3.3`. Значение подписи `r‖s` little-endian — российские библиотеки (`s‖r` big-endian) Kalkan отвергает, их не подставлять. XML: C14N 1.0 + enveloped + C14N#WithComments, URN `urn:ietf:params:xml:ns:pkigovkz:xmlsec:algorithms:*`; несколько подписей в одном XML — `signXML(xml, {excludeSignatures: true})`; префикс `ds` не менять (серверы на libxml2).
63. Профиль ЭЦП (страница `gost-kz-profile`): p12 и пароль в localStorage `widget.gostkz.profile.<user_id>.<company_id>`, шифрование AES-GCM-256 неизвлекаемым CryptoKey из IndexedDB `damubpm_gostkz` (хранилище `keys`, запись `master.<user_id>`), AAD `gostkz-profile:<user_id>:<company_id>`; на сервер ничего не передаётся, нужен HTTPS. Текущий пользователь — `this.accountService.userValue.sessioninfo.id`. Подпись сохранённой ЭЦП на других страницах — метод `loadSavedKey(companyId)` из reference, без своих вариантов формата хранения; при ошибке «не настроена» вести пользователя на `gost-kz-profile`.
64. Демо всех возможностей — страница `gost-kz-demo`. При переносе на другой стенд файл `/cms/js/gost-kz.js` кладётся отдельно (проверить, что открывается по `https://<стенд>/cms/js/gost-kz.js`), страницы — патчем.

## Сущности CORE и BPMS (кратко)

65. Таблица = `entities.code`, колонка = `entity_attrs.code`, схема `public`. Имена колонок не угадывать: сверять с `references/damubpm_core_bpms_entities.md`, при отсутствии — `get_entity_detail` или `information_schema.columns`.
66. Во всех таблицах есть `id` (bigserial), `sys$uuid` (varchar), `in$trash` (smallint). `created_at`/`created_by`/`updated_at` — почти везде, `updated_by` — только в 9 таблицах из 508: без проверки не использовать.
67. Типы: `reference` = bigint на `id` цели (`entity_attrs.entity_link_id`), `boolean` = smallint 0/1 (`is_active = 1`), `integer` = bigint, `double` = numeric, `timestamp`/`current_*` = timestamptz, `text`/`longtext` = text. Ссылка у не-reference поля (архивы `bp_*_arc`, `error_rows.entity_code`, `filter_set_users.set_code`) — логическая, без FK.
68. Формульные атрибуты (`is_formula = 1`) физической колонки не имеют (57 из 60): это SQL-выражение с алиасом `main`, вычисляется в автозапросах и `Detail`; в прямом SQL, `SqlInsert`/`SqlUpdate` их нет.
69. Полиморфные ссылки без FK: `tasks`, `task_hst`, `eds_row`, `changed_rows` — `entity_id` + `entity_pk` **varchar** (сравнивать `entity_pk = x.id::text`); `global_msg.pk` varchar; `sla_pk.pk`, `acc_moves.entity_pk`, `core_comments.req_id` — integer; `bp_instances.entity_pk` — сущность из `bp_processes.action_entity_id`; `trash`, `locked_rows`, `files_editing`, `error_rows` — по `sys$uuid` записи; `recent_rows`, `table_logs` — `table_name` + `pk`.
70. ТЧ: родитель `table_parts.entity_id`, строки — таблица `table_parts.entity_link_id`, связь — `table_parts.link_attr_id` (атрибут дочерней сущности). Отдельной таблицы связей нет.
71. Люди и оргструктура: `users` (учётка; `dep_id`, `company_id`, `active_uc` → `users_companies`, `person_id` → `persons`, `lm_user_id`), `users_companies` (карточка сотрудника: `company_id`, `deps_id`, `staff_position_id`), `user_roles(user_id, role_id)`, `deps(company_id, parent_id, manager_id)`, `companies(parent_id, main_dep_id)`, `task_staff` — должностное лицо для маршрутов.
72. BPMS: `bp_processes` ─< `bp_process_vars`, `bp_points` (`type_id`, `subprocess_id`, `ut_tpl_id`, актёры), `bp_sequence_flows`, `bp_process_roles`; точка ─< `bp_point_vars`, `bp_point_sfs` (`is_incoming`), `bp_point_datamaps` (маппинг подпроцесса), `bp_points_ui_blocks` ─< `_n` ─< `_n_cpv`. Исполнение: `bp_instances` (`parent_id`, `parent_task_id`, `entity_pk`) ─< `bp_tasks` (`user_id`, `is_open`, `point_id`) ─< `bp_task_actors`; журнал `bp_point_jrns` ─< `bp_point_jrn_vars`. `bp_points.code` уникален глобально; ключ переноса переменной — `process_id` + `code`. В `tasks` исполнитель — `manager_id`, срок — `due_at`.

## Ход выполнения БП по WebSocket, pkg/bp_progress (кратко)

73. Прогресс длительного scriptTask показывать только через `pkg/bp_progress`, свой WebSocket-код не писать: `local p = dbrequire("pkg/bp_progress").start({sys = sys, title = "…", total = n, can_cancel = true})`, в цикле `p:step(i, "…")` (или `p:set(percent, status)`, `p:inc()`, `p:setTotal()`, `p:text()`, `p:heartbeat()`), в конце обязательно `p:done(status, {url = …})` / `p:fail(err)` / `p:cancel()`. `P.run(opts, fn)` сам ставит финал и ловит Lua-ошибку («строка N: …»). `sys` передавать явно.
74. Получатель: `opts.user_id` → `created_by` корневого экземпляра (цепочка `bp_instances.parent_id`) → `sys.user_id`; не определён — объект `disabled`, процесс не падает. Доп. адресаты — `notify_user_ids`. Ключ по умолчанию `bp-<root_instance_id>`: все шаги и подпроцессы одного запуска пишут в одну строку панели; отдельная строка — свой `key`.
75. Доставка: `SendWSAsync(<params.ws_host_port или GetHTTPListenHostPort()>, "/restapi/ws/ServeMsgToUser", JsonToString({version=1, type="bp_progress", event_id, room="9999", receiver=user_id, data}))` — тот же маршрут и поля, что у `url_notification`. `data`: id, key, seq, user_id, instance_id, root_instance_id, process_code, title, status, state (running/done/error/cancelled), percent (нет — неопределённая полоса), current, total, url, error, can_cancel, cancel_requested, elapsed_sec, extra. Каждый `SendWSAsync` — новое соединение, порядок не гарантирован: клиент сравнивает `seq`.
76. Частота: не больше `max_per_sec` (4) отправок в секунду на ход, и только при изменении целого процента, статуса, шага или `fields`; финал и `fields.force` уходят всегда. `p:step` можно звать на каждой итерации — без изменений нет ни SQL, ни сети.
77. Состояние дублируется в `bpms_progress` (уникально `user_id + code`; очистка завершённых старше 7 дней при `P.start`). REST `bp_progress` (only_auth, только свои записи): GET — running + завершённые за 60 мин (до 20), закрывает `running`, если корневой экземпляр finished/terminated; POST `cancel {id}` (409 `not_cancellable`), `hide {ids}`, `hide_finished`. Отмена кооперативная: скрипт сам проверяет `p:isCancelled()` и вызывает `p:cancel()`; без проверки `can_cancel` не ставить.
78. Виджет `damubpm_design`: `type = bp_progress` → `bppOnMessage` → панель `section.damu-bpp` (z-index 2147482000), восстановление через GET при загрузке, резервный опрос раз в 5 с при молчании WS, `done` скрывается через 8 с, error/cancelled — до закрытия, «нет обновлений» после 15 мин. Свои страницы слушают `window` событие `damu-bp-progress` (`detail` = `data`), собственный сокет не открывать.
79. Во время scriptTask открытой транзакции нет — записи `bpms_progress` видны REST сразу. В SQL модуля пустые значения из Lua — `nullif(?, '')::bigint` (голый `?::bigint` с `""` падает). `GetParamValue` отсутствующего параметра пишет ошибку в журнал при каждом вызове — читать `params` SQL-запросом и кэшировать. `Sleep(n)` — миллисекунды.
80. Демо — БП `bp_progress_demo` (входы `steps`, `delay_ms`, `fail_at`; роль admin). Объекты для переноса: сущность `bpms_progress` (с индексами), luas `pkg/bp_progress`, REST `bp_progress`, виджет `damubpm_design`; после переноса пользователям обновить страницу.

## QR-коды, картинки PDF, zip (кратко, сборка 2.0.16+)

81. QR в PDF читать так: `PDFImages(path)` → картинки `{obj, width, height, filter, data, err}` (PNG, для DCTDecode — JPEG) → `QRDecode(im.data)` → `{data, text, x, y}`; части склеивать в порядке объектов PDF, ссылки `http(s)://` отделять. Рендер страницы soffice (`draw_png_Export`, 300 dpi) плотные QR (версия 40) не читает — только запасной путь. `PDFImages` принимает путь к файлу: содержимое из хранилища сначала `WriteFile` во `TempDir()`, после работы удалить.
82. `UnzipString(zipData)` → `{name, data}` (лимит 64 МиБ), пара к `ZipString`. Все три функции при ошибке возвращают пустую таблицу, текст и `code ~= 0`; нет QR на картинке — пустой список и `code = 0`. QR, созданные zxing-cpp writer (ECI 899), gozxing не читает — для тестов генерировать QR другой библиотекой (segno).
83. `FileContent(id, user_id[, thumb])` возвращает `filename, contentType, data, err, code` (при ошибке первым идёт nil). Готовый разбор справок eGov — БП `egov_spravka_parse` (модуль `egov`): вход `file_id` или `file_code`, выход `result` (JSON), `xml`.

## Фильтры списков (кратко)

84. Фильтры списка (шаблон `list`) — `filter_sets` (`pages.filter_set_id`, авто-набор с кодом сущности) ─< `filter_set_cols` (колонка/фильтр: `alias`, `title`, `nn`, `is_advanced`, `default_dtl_id`) и `filter_set_dtls` (как фильтровать: атрибут, `data_type_id`, `query_id`, `fixed`, `by_child_attr`, `subquery`). Шаблон читает их при открытии через query `get_filter_cols_by_code` — страницу перегенерировать не нужно, только сбросить кеш (любой MCP `db_execute_sql`; правки через `lua_exec` кеш не чистят).
85. `fixed = 1` у детали из `default_dtl_id` — быстрый фильтр над списком: с запросом вариантов (`dtl.query_id`, иначе `def_sel_query` справочника) — кнопки `p-selectButton` «Все | …» по `id` и `name`/`title`, без запроса — поле ввода. `filter_set_cols.def_query_id` шаблон не читает.
86. `by_child_attr = 1` + `subquery`: условие вставляется в WHERE как есть (алиас `main`, колонка в query не нужна). Значение — в **один** `?`; reference приходит строкой `(1,2)` (`flt$x$in$=(1,2)`): `in ?`/`in #` не работают, писать `(<выражение>)::text = any(string_to_array(regexp_replace(?::text, '[^0-9,]', '', 'g'), ','))`. `#` заменяется значением только в строковом режиме (`ilike '%#%'`).
87. Ключ переноса деталей — `set_id + entity_attr_id` (у каждой детали в наборе свой атрибут; нет свободного — атрибут-формула без колонки), колонок — `set_id + alias`. Набор переносится целиком: детали и колонки, которых нет в файле, на приёмнике удаляются. Query вариантов с `entity_id` — `no_check_grant = 1`, иначе у не-admin он падает на ограничениях видимости. Проверка: `QueryWithCount("?code=<query>&flt$<alias>$in$=(2)&page=1&perpage=1", user_id)` под admin и не-admin, «Есть + Нет = всего».

## pkg/s3 (кратко, сборка 2.0.19+)

88. `local s3 = require("pkg/s3")`; вызов — `result, err, code = s3.<функция>(endpoint, accessKeyId, secretAccessKey, useSSL, …, options)`. `code`: 1 — параметры, 2 — подключение, 3 — S3, сеть или файл; код S3 в конце текста: `[NoSuchKey]`. `endpoint` без `https://`. Подключения брать из `s3bucket`, ключи в браузер не отдавать. Общие опции: `timeout` (60 с, для файлов и массовых операций без ограничения), `region`, `pathStyle`, `sessionToken`, `maxRetries`; неизвестная опция — ошибка.
89. Глобальные `S3GetObject`, `S3ListObjects`, `S3UploadObject` — старые: не подставляют ключи `DAMU_S3…` из окружения, считают `usessl = 0` истиной (передавать `usessl == 1`), не проверяют сертификат, для пустого списка возвращают `nil`. В новом коде — `s3.getObject`, `s3.listObjects`, `s3.uploadObject`: подставляют ключи, понимают `0`/`1`, проверяют сертификат (`DAMU_S3_INSECURE_SKIP_VERIFY=1` отключает), возвращают пустой массив.
90. Списки в интерфейсе — `s3.listObjectsPage` (`objects`, `prefixes`, `nextToken`), не `listObjects`. `s3.bucketStats` обходит все объекты — считать в кроне. Большие файлы — `downloadObject` или `presignedGetObject`, не `getObject`.
91. `s3.set…` заменяет настройку целиком (прочитать → поправить → записать), пустое значение — ошибка, удаление — `s3.remove…`. Поля lifecycle и репликации — как в AWS (`Rules`, `Status`, `Filter`), CORS и уведомлений — свои (`allowedOrigins`, `events`). Теги — только латиница.
92. `s3.removeObjects`/`s3.removePrefix` возвращают `{removed, errors}` — проверять `#errors` даже при `code = 0`; папку указывать с `/` на конце; в бакете с версиями без `versionId`/`versions` ставится только маркер. Перед удалением проверять ссылки в `files` (`s3bucket_id`, `filepath`).
93. Временные ссылки привязаны к `endpoint`: он должен открываться из браузера, внешний адрес передавать вместе с `region`. Загрузка из браузера с ограничением размера и типа — `s3.presignedPostPolicy` (поля `fields`, затем `file`), нужен CORS.
94. Пользователи MinIO (сборка 2.0.20+): `s3.adminListUsers`, `adminGetUser`, `adminAddUser(…, accessKey, secretKey, {policies, disabled})`, `adminSetUserSecret`, `adminSetUserStatus`, `adminSetUserPolicies` (заменяет список, `{}` снимает все), `adminRemoveUser`; политики — `adminListPolicies`, `adminSetPolicy`, `adminRemovePolicy`. Нужны сервер MinIO, ключ с `consoleAdmin` и открытый путь `/minio/admin/`; коды — `[XMinioAdminNoSuchUser]`, `[UserAlreadyExists]`, `[XMinioAdminNoSuchPolicy]`, `[AdminAPIUnavailable]`. На старой сборке функции равны `nil`.
95. В своём сервисе запретить менять, блокировать и удалять ключ самого подключения (`s3bucket.access_key_id`, `DAMU_S3…` раскрывать через `os.getenv`) и предупреждать, если ключ стоит в других `s3bucket` с тем же `endpoint`. `secretKey` не писать в журнал и БД: прочитать его обратно нельзя, показать один раз после создания.
