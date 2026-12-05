# DamuBPM: сущности модулей CORE и BPMS — поля и связи

Справочник метаданных платформы для разработки. Собран 05.12.2026 из метаданных платформы (таблицы `entities`, `entity_attrs`, `data_types`, `table_parts`, `information_schema`): 508 сущностей (CORE 450, BPMS 58), 3175 прикладных полей. Перед SQL, Lua, страницами и БП сверяй здесь имена таблиц, колонок, типы и направление ссылок. Если поле здесь не найдено, оно могло появиться позже: проверь `get_entity_detail` или `information_schema.columns`.

## 1. Как читать справочник

- Сущность = физическая таблица PostgreSQL в схеме `public`: имя таблицы = `entities.code`, имя колонки = `entity_attrs.code`. Физические таблицы есть у всех 508 сущностей.
- Колонка «→ Ссылка» = `entity_attrs.entity_link_id`. У типа `reference` это `bigint` с `id` целевой таблицы. Пометка «(логич.)» значит, что тип не `reference` (integer/varchar/boolean), а ссылка указана только в метаданных: FK нет, join пиши сам и осторожно.
- Флаги: `R` обязательно на сервере (`rq`), `U` уникально (`uq`), `O` ключ переноса между стендами (`is_object`, участвует в Upsert патчей и GitLab-YAML), `F` формула (`is_formula`).
- «Табличные части»: `код ТЧ → дочерняя сущность.поле связи`. «На неё ссылаются»: поля сущностей CORE/BPMS, указывающие на таблицу. Ссылки из прикладных модулей (its, itsm, c, flt…) в этот список не входят.

## 2. Системные колонки и типы

Есть во **всех** 508 таблицах и не повторяются в описаниях:

| Колонка | Тип PG | Смысл |
|---|---|---|
| `id` | bigserial | Первичный ключ, на него ссылаются все `reference` |
| `sys$uuid` | varchar | UUID записи; на него завязаны `trash`, `locked_rows`, `error_rows.entity_uuid`, лицевые счета its_coa |
| `in$trash` | smallint | Пометка «в корзине»; используется корзиной (`trash`) при `entities.use_trash = 1` |

Обычно есть, но не везде: `created_at` (timestamptz), `created_by` (→ `users`), `updated_at` (timestamptz). Колонка `updated_by` есть только в 9 таблицах из 508: не используй её без проверки.

Типы данных (`data_types.code` → PostgreSQL):

| Тип DamuBPM | PG | Замечание |
|---|---|---|
| `reference` | bigint | id записи `entity_link_id` |
| `varchar` | varchar | |
| `text`, `longtext` | text | |
| `integer` | bigint | |
| `double` | numeric | в Lua тип `double` обрезается до 2 знаков, координаты храни в `varchar` |
| `boolean` | smallint | значения **0/1**, не true/false: `where is_active = 1` |
| `date` | date | |
| `timestamp`, `current_datetime`, `current_and_on_update_datetime` | timestamptz | последние два заполняются автоматически |
| `jsonb` | jsonb | |
| `serial` | bigserial | только `id` |
| `uuid` | uuid | |

Формулы (`F`): 57 из 60 формульных полей CORE/BPMS **не имеют физической колонки**. Формула — SQL-выражение с алиасом основной таблицы `main` (пример: `apis.out_cnt = (select count(1) from apis_out o where o.apis_id = main.id)`), вычисляется в автозапросах и `Detail`. В прямом SQL по таблице такой колонки нет; в `update/insert` её не пиши.

Типы сущностей (`entity_types`), набор полей по умолчанию:

| Тип | Поля по умолчанию | Назначение |
|---|---|---|
| `reference` | id, code, title, created_by, updated_at | справочник; `code` обычно уникален и `is_object` |
| `table` | id | строки табличных частей и служебные таблицы |
| `document` | id, code, title, created_at, updated_at, updated_by | документ |
| `treeReference` | id, code, title, parent_id, is_group, created_at, updated_at | дерево |
| `its_req` | company_id, staff_position_id, project_id, docnum, req_id, stat_id, users_companies_id… | заявка ITS с маршрутом и статусом |
| `qol_doc_tp` | id, created_at, created_by, updated_at | ТЧ документов qol |

## 3. Карта ключевых связей

### 3.1 Метаданные: модуль → сущность → атрибут

```
modules ─< entities ─< entity_attrs >─ data_types
              │  entity_type_id → entity_types ─< entity_type_attrs
              │  parent_entity_id / parent_entity_attr_id → entities / entity_attrs
              │  detail_id → details ─< detail_queries ─< detail_query_field
              │  list_page_id / detail_page_id / lookup_page_id → pages
              │  def_sel_query_id → queries;  task_approve_t_id → task_approve_t
              ├─< table_parts (entity_id = родитель; entity_link_id = сущность строк; link_attr_id = поле строки → родитель)
              │      ─< table_part_cols (attr_id) ─< table_part_cols_a (attr_id, ui_comp_id, t_id) ─< table_part_cols_a_pv (param_id → ui_comp_params)
              │      ─< table_part_param_values (param_id → table_part_params);  table_parts_tp (вложенные ТЧ)
              ├─< queries, details, filter_sets ─< filter_set_dtls / filter_set_cols
              ├─< entity_grants (role_id, view_limit_id → entity_view_limits) ─< entity_grants_edit_attr
              ├─< entity_validators, error_check ─< error_check_attr, entity_idx ─< entity_idx_attr, entity_fk ─< entity_fk_attr
              └─< bp_processes (action_entity_id)
entity_attrs: entity_link_id → entities (цель ссылки), ui_component_id → ui_components, list_id → lists, rule_id → entity_attr_update_rules
```

- Чтобы найти, какая таблица стоит за ссылкой: `select l.code from entity_attrs a join entities e on e.id=a.entity_id join entities l on l.id=a.entity_link_id where e.code=:ent and a.code=:attr`.
- Строки ТЧ хранятся в обычной таблице `table_parts.entity_link_id`, связь с родителем — колонка `link_attr_id` этой таблицы (часто `<родитель>_id`). Отдельной таблицы связей нет.

### 3.2 Страницы и UI

```
pages (entity_id, page_type_id → page_types, tpl_id → page_tpls, query_id, detail_id, filter_set_id, angular_widget_id, module_id)
  ─< pages_ui_blocks (pages_id, ui_block_tpl_id, ui_width_id)
       ─< pages_ui_blocks_n (pages_ui_blocks_id, t_id → pages_ui_blocks_n_t, attr_id, tp_id → table_parts, block_id → pages_ui_blocks, ui_comp_id)
            ─< pages_ui_blocks_n_cpv (param_id → ui_comp_params)   ─< pages_ui_blocks_n_tpv (param_id → table_part_params)
  ─< page_params (cls_id → page_param_cls), page_links, page_cus_blocks (place_id → page_cus_block_places)
page_menu (page_id, parent_id → page_menu, angular_menu_id, bp_process_id, its_kb_page_id) ─< page_menu_role
ui_components ─< ui_comp_params (comp_id, attr);  ui_component_data_types (data_type_id, component_id)
dashboards ─< dashboards_page (page_id) ─< dashboards_page_role / _exrole;  dashboards_ava_page ─< _role / _user
angular_menu (place_id, parent_id, bp_process_id) ─< angular_menu_role;  menus (id_hi, page_id, bp_process_id) ─< role_menus
```

`entity_ui_blocks` / `entity_ui_blocks_n` — устаревший механизм блоков сущности; для Angular-страниц используй `pages_ui_blocks*`.

### 3.3 Пользователи, роли, оргструктура

```
users (dep_id → deps, company_id → companies, active_uc → users_companies, person_id → persons, lm_user_id → users, job_title_id, stat_id, city_id)
  ─< user_roles (role_id, ldap_id) >─ roles (module_id, home_page_id → pages, default_dashboard_id → dashboards)
  ─< users_companies (company_id, deps_id, staff_position_id, project_id, task_staff_id, adm_header_id / func_header_id → users)
  ─< user_dep, users_project, users_alternate (user_id = заместитель), users_loginas, user_cont, emp_gph
companies (parent_id, main_dep_id → deps, cat_id → companies_cat) ─< companies_bank, companies_adr, companies_cont, companies_taxreg, companies_nds, companies_founder…
deps (company_id, parent_id → deps, manager_id → users, users_companies_id) ─< deps_head, dep_grp (type_id → dep_grp_type) ─< dep_grp_user
staff_position (company_id, deps_id, hr_position_id → hr_position)
task_staff (formula | user_id | staff_position_id | users_companies_id, company_id, entity_id) — «должностное лицо» для маршрутов
```

Доступы: `entity_grants` (сущность × роль, флаги is_insert/update/delete/list_view/detail_view), `entity_view_limits` (SQL-подзапрос видимости), `bp_process_roles` (`can_run`), `role_rest_services`, `role_menus`, `angular_menu_role`, `page_menu_role`, `dashboards_page_role`, `mcp_method_role`, `report_page_role`, `roles_canassign`.

### 3.4 BPMS: модель процесса

```
bp_processes (code, module_id, type_id → bp_process_types, action_entity_id → entities, entity_event_type_id → entity_event_types,
              wf_status_attr_id → entity_attrs, wf_id_var_id → bp_process_vars, is_active, is_public, condition_action, diagram/svg)
  ─< bp_process_vars (process_id, code, data_type_id, entity_link_id, is_input / is_output / is_array / is_rq)
  ─< bp_points (process_id, type_id → bp_point_types(sub_type_id), subprocess_id → bp_processes, ut_tpl_id → bp_ut_tpls,
               usertask_page_id → pages, actor_type_id / actor_var_id / actor_role_id / actor_user_id, script_txt, wf_status_attr_value)
       ─< bp_point_vars (var_id; is_input / is_output / is_rq / cond_rq_*)
       ─< bp_point_sfs (sf_id → bp_sequence_flows, is_incoming)       ← вход/выход точки
       ─< bp_point_datamaps (var_src / var_dst / var_src_out → bp_process_vars)  ← маппинг переменных подпроцесса
       ─< bp_point_sf_output_vars (sf_id, var_id, is_rq)
       ─< bp_points_ui_blocks ─< bp_points_ui_blocks_n (var_id, t_id, ui_comp_id) ─< bp_points_ui_blocks_n_cpv
       ─< bp_points_cus_blocks (place_id)
  ─< bp_sequence_flows (process_id, code, cond, is_condition)
  ─< bp_process_roles (role_id, can_run)
bp_process_types ─< bp_process_type_vars (шаблон переменных типа процесса: workFlow, entityEvent, entityAction…)
bp_rule (entity_id) ─< bp_rule_ca (cond_field1 → entity_attrs, act_bp_process_id, act_param1_id → bp_process_vars)
brm_rules ─< brm_rule_rows / brm_rule_cols / brm_rule_params ─< brm_rule_values (row_id, col_id)
```

### 3.5 BPMS: исполнение

```
bp_instances (process_id, parent_id → bp_instances, parent_task_id → bp_tasks, parent_point_id / finish_point_id → bp_points,
              entity_pk, is_finished, is_terminated, error_text, start_ts / finish_ts, root_uuid)
  ─< bp_tasks (instance_id, point_id, user_id, is_open, is_overdue, timer_at, closed_by, closed_at) ─< bp_task_actors (user_id)
  ─< bp_point_jrns (point_id, user_id, exec_at) ─< bp_point_jrn_vars (point_var_id, value)
  ─< bp_point_waits (point_id, is_wait)
bp_instances_arc / bp_tasks_arc — архивы: те же поля, но типа integer (ссылки логические, без FK)
bp_task_start_events — глобальные обработчики при старте задач (id=2 set_status)
```

`bp_instances.entity_pk` хранит только PK записи; сущность берётся из `bp_processes.action_entity_id`.

### 3.6 Задачи и маршруты согласования

```
task_approve_t (user_id = владелец личного шаблона) ─< task_approve_t_s (step_nn, nn, user_id, staff_id → task_staff, type_id → task_types,
        rt_id → task_approve_t_s_rt, role_id, approve_type_id → task_approve_type, dep_grp_type_id, filluser_id)
     ─< task_approve_t_s_c (bp_process_id, res_id → task_approve_res)  ─< _roles (role_id)  ─< _term (term_id → notify_term)  ─< _event (event_type_id, bp_process_id)
tasks (entity_id + entity_pk, approve_t_s_id → task_approve_t_s, approve_res_id → task_approve_res, status_id → task_statuses,
       type_id → task_types, manager_id → users, parent_id → tasks, instance_id, project_id, workspace_id → projects_workspace, prior_id)
  ─< tasks_task (task_id), tasks_files, tasks_fyi, tasks_checklists ─< tasks_checklists_checks
task_hst (entity_id + entity_pk, task_id, parent_id → task_hst, file_id, files jsonb) — «Ход исполнения»
task_approve_res (bp_process_id, task_type_id, rejected) — результаты/кнопки согласования
```

### 3.7 Файлы, печать, интеграции, перенос

```
files (dir_id → dirs, s3bucket_id, preview_file_id → files, filepath, filename, detail_md5) ─< files_eds, files_otl, files_editing, files_ver (file_id)
dirs (allowed_ftg_id → file_type_groups, restservice_id → rest_services, s3bucket_id, on_upload_script / on_read_script)
exp_templates (entity_id, src_id → exp_temp_srcs, detail_id, ftype_id → exp_tmp_ftypes, docx_file_id → files) ─< exp_templates_user
fodt_tpl_versions / fodt_tpl_sessions (exp_template_id);  fodt_collab* / fods_collab* (files_id) — совместная правка
rest_services (module_id, res_content_type_id) ─< role_rest_services, rest_srv_hdrs (service_id)
crontab (interval_id, module_id, remote_cis_id);  luas, lua_autoloads, template_funcs, websocket_scripts — скрипты
di_chs (ch_type_id → di_ch_types, provider_id) ─< di_ch_procs (proc_id → di_procs);  di_templates (ch_id, entity_id) ─< di_template_files
patch_out (remote_cis_id) ─< patch_out_obj (entity_id, id_object, object_code), patch_out_gitlab;  patch_in ─< patch_in_obj
mcp_method (bp_process_id) ─< mcp_method_input (datatype_id → mcp_datatype, object_id → mcp_object), mcp_method_role
params (module_id, data_type_id, component_id, entity_link_id) ─< param_ref_value;  role_params, user_params, domain_param_values
```

### 3.8 Полиморфные связи (без FK)

| Таблица | Ключ записи | Как связывать |
|---|---|---|
| `tasks`, `task_hst`, `eds_row`, `changed_rows` | `entity_id` + `entity_pk` (varchar) | `entities.code` даёт таблицу, `entity_pk` = её `id` (как текст — сравнивай `entity_pk = x.id::text`) |
| `global_msg` | `entity_id` + `pk` (varchar) | то же |
| `read_rows` | `entity_pk` (varchar) + `user_id`, без `entity_id` | сущность определяется контекстом вызова |
| `sla_pk` | `entity_id` + `pk` (integer) | то же |
| `core_comments` | `entity_id` + `req_id` (integer) | то же |
| `acc_moves` | `entity_id` + `entity_pk` (integer) | то же |
| `bp_instances` | `entity_pk` | сущность = `bp_processes.action_entity_id` |
| `trash`, `locked_rows` | `entity_id` + `entity_uuid` | `entity_uuid` = `sys$uuid` записи |
| `error_rows` | `entity_code` + `entity_uuid` + `attr_code` | по коду сущности и `sys$uuid` |
| `files_editing` | `entity_uuid` | `sys$uuid` записи |
| `recent_rows`, `table_logs` | `table_name` + `pk` | имя таблицы = `entities.code` |
| `patch_out_obj`, `patch_in_obj` | `entity_id` + `id_object` / `object_code` | объект переноса |

## 4. Правила, чтобы не ошибаться

1. Не придумывай колонки: сверяйся с разделом 6. Частые ловушки: `bp_points.code` уникален глобально (флаг `U`), а не в пределах процесса; ключ переноса `bp_process_vars` — пара `process_id` + `code`; в `tasks` срок — `due_at`, исполнитель — `manager_id` (не `user_id`); в `bp_tasks` исполнитель — `user_id` и `bp_task_actors`.
2. Булевы поля — `smallint` 0/1 (`is_active = 1`), а не `true`.
3. `entity_pk` в `tasks`, `task_hst`, `eds_row`, `changed_rows`, `read_rows`, `exp_result` и `global_msg.pk` — **varchar**: `t.entity_pk = d.id::text`, без приведения индекс не работает и бывает ошибка типов.
4. `updated_by` почти нигде нет; `created_by`/`created_at`/`updated_at` проверяй по `information_schema.columns`, если таблица нестандартная.
5. Формульные поля (`F`) физически не существуют — их значения берутся из автозапросов/детали, в `SqlInsert/SqlUpdate` и в прямом SQL их нет.
6. Ссылки с пометкой «(логич.)» (например `bp_instances_arc.*`, `bp_tasks_arc.*`, `error_rows.entity_code`, `filter_set_users.set_code`) — это integer/varchar без FK.
7. Пользователь системы — `users`; сотрудник в организации — `users_companies` (через `users.active_uc`); физлицо — `persons`. Подразделение пользователя: `users.dep_id` или `users_companies.deps_id`.
8. Роль процесса: `bp_process_roles(process_id, role_id, can_run = 1)`; доступ к данным: `entity_grants` + `entity_view_limits`; доступ к REST: `role_rest_services`.
9. Связь ТЧ: родитель `table_parts.entity_id`, строки `table_parts.entity_link_id`, поле связи `table_parts.link_attr_id` (это атрибут **дочерней** сущности).
10. Код сущности, атрибута, процесса, страницы и т.п. — поле `code`; для переноса между стендами ключ Upsert — атрибуты с флагом `O`.
11. Метаданные (entities/entity_attrs/pages/bp_*) меняй через MCP-методы и публикацию сущности, а не прямым `ALTER TABLE`: публикация создаёт колонки, автозапросы и детали, страницы обновляет перегенерация.
12. Архивы `bp_instances_arc` / `bp_tasks_arc` не связаны FK — при поиске истории объединяй с основными таблицами через `union all`.


## 5. Индекс сущностей


### CORE — ядро платформы (450)

| Таблица | Наименование | Тип | Полей | ТЧ |
|---|---|---|---|---|
| [`acc_cls`](#acc_cls) | Классификатор счетов | reference | 3 | 1 |
| [`acc_cls_attrs`](#acc_cls_attrs) | Атрибуты классификатора счета | reference | 7 |  |
| [`acc_datas`](#acc_datas) | Наборы данных для заполнения аналитики | reference | 4 |  |
| [`acc_move_acc_cls`](#acc_move_acc_cls) | acc_move_acc_cls | table | 2 |  |
| [`acc_moves`](#acc_moves) | acc_moves | document | 6 |  |
| [`acc_oper_posts`](#acc_oper_posts) | Проводки в операции | reference | 5 |  |
| [`acc_opers`](#acc_opers) | Операции | reference | 3 | 1 |
| [`acc_posts`](#acc_posts) | Проводки | reference | 5 |  |
| [`accounts`](#accounts) | Контрагенты | reference | 76 |  |
| [`admin_menu`](#admin_menu) | Меню администратора | reference | 6 | 1 |
| [`admin_menu_item`](#admin_menu_item) | Пункты меню | table | 9 |  |
| [`adr_type`](#adr_type) | Тип адреса | reference | 2 |  |
| [`ai_prompt`](#ai_prompt) | AI Prompts | reference | 2 |  |
| [`angular_menu`](#angular_menu) | Меню для Angular | reference | 11 | 1 |
| [`angular_menu_place`](#angular_menu_place) | Местоположение меню | reference | 2 |  |
| [`angular_menu_role`](#angular_menu_role) | Роли для Angular | table | 2 |  |
| [`angular_widget`](#angular_widget) | Angular Widgets | reference | 5 |  |
| [`api_groups`](#api_groups) | Группы API | reference | 2 |  |
| [`apis`](#apis) | Справочник по API | reference | 7 | 2 |
| [`apis_in`](#apis_in) | Входящие параметры | table | 5 |  |
| [`apis_out`](#apis_out) | Исходящие параметры | table | 5 |  |
| [`auth_profiles`](#auth_profiles) | Профиль авторизации | reference | 2 |  |
| [`auth_tokens`](#auth_tokens) | Токены входа | reference | 9 |  |
| [`biz_region`](#biz_region) | Бизнес регион | reference | 4 |  |
| [`bp_instance_debug`](#bp_instance_debug) | Отладка инстанции | reference | 3 |  |
| [`changed_rows`](#changed_rows) | Измененные объекты | table | 4 |  |
| [`cities`](#cities) | Населенные пункты | reference | 5 |  |
| [`cms_css`](#cms_css) | CMS CSS | reference | 3 |  |
| [`cms_js`](#cms_js) | CMS JS | reference | 4 |  |
| [`cms_mp`](#cms_mp) | Мастер страницы CMS | reference | 5 |  |
| [`cms_p`](#cms_p) | CMS страницы | reference | 9 | 1 |
| [`cms_p_editor`](#cms_p_editor) | Редакторы | reference | 4 |  |
| [`cms_svg`](#cms_svg) | CMS SVG | reference | 3 |  |
| [`companies`](#companies) | Организации | reference | 42 | 11 |
| [`companies_adr`](#companies_adr) | Адреса компаний | table | 12 |  |
| [`companies_bank`](#companies_bank) | Банковские счета | table | 6 | 1 |
| [`companies_bank_currency`](#companies_bank_currency) | Взаиморасчеты в валютах | table | 2 |  |
| [`companies_branch`](#companies_branch) | Филиалы | table | 1 |  |
| [`companies_cat`](#companies_cat) | Категория компании | reference | 2 | 1 |
| [`companies_cat_role`](#companies_cat_role) | Роли у первого руководителя | table | 2 |  |
| [`companies_cont`](#companies_cont) | Контакты | table | 3 |  |
| [`companies_founder`](#companies_founder) | Учредители компании | table | 5 |  |
| [`companies_nds`](#companies_nds) | Постановка на учет НДС | table | 6 |  |
| [`companies_registrator`](#companies_registrator) | Регистраторы организации | table | 2 |  |
| [`companies_taxbenef`](#companies_taxbenef) | Налоговые льготы | table | 6 |  |
| [`companies_taxreg`](#companies_taxreg) | Регистрация в налоговом органе | table | 5 |  |
| [`companies_template`](#companies_template) | Шаблоны компаний | reference | 5 |  |
| [`companies_workspace`](#companies_workspace) | Рабочее место | table | 3 |  |
| [`cont_groups`](#cont_groups) | Contact Groups | reference | 2 |  |
| [`cont_types`](#cont_types) | Contact Types | reference | 7 |  |
| [`core_comments`](#core_comments) | Комментарии | reference | 5 | 2 |
| [`core_comments_files`](#core_comments_files) | Файлы | table | 2 |  |
| [`core_comments_users`](#core_comments_users) | Пользователи | table | 2 |  |
| [`core_event_types`](#core_event_types) | core_event_types | reference | 2 |  |
| [`core_health`](#core_health) | Core health | table | 3 |  |
| [`core_holiday`](#core_holiday) | Праздничные дни | reference | 5 |  |
| [`countries`](#countries) | Страны | reference | 3 |  |
| [`cron_url_vars`](#cron_url_vars) | Переменные регулярных | reference | 4 |  |
| [`cron_urls`](#cron_urls) | Регулярные обработки | reference | 6 |  |
| [`crontab`](#crontab) | Планировщик заданий | reference | 12 |  |
| [`crontab_interval`](#crontab_interval) | Интервал | reference | 2 |  |
| [`curs`](#curs) | Currencies | reference | 3 |  |
| [`cus_pages`](#cus_pages) | Кастомные страницы | reference | 5 |  |
| [`custom_params`](#custom_params) | Custom Params | table | 3 |  |
| [`customs`](#customs) | Customs | table | 3 |  |
| [`dashboard_rows`](#dashboard_rows) | Строки дэшбордов | table | 3 |  |
| [`dashboards`](#dashboards) | Дэшборды | reference | 3 | 3 |
| [`dashboards_ava_page`](#dashboards_ava_page) | Доступные для выбора страницы | table | 4 | 2 |
| [`dashboards_ava_page_role`](#dashboards_ava_page_role) | Доступные страницы для ролей | table | 2 |  |
| [`dashboards_ava_page_user`](#dashboards_ava_page_user) | Выбранные пользователями Доступные для выбора страницы | table | 2 |  |
| [`dashboards_page`](#dashboards_page) | Страницы | table | 4 | 2 |
| [`dashboards_page_exrole`](#dashboards_page_exrole) | Не показывать следующим ролям | table | 2 |  |
| [`dashboards_page_role`](#dashboards_page_role) | Роли | table | 2 |  |
| [`data_types`](#data_types) | Типы данных | reference | 13 |  |
| [`data_types_fmt`](#data_types_fmt) | Форматирование | table | 3 |  |
| [`db_schema`](#db_schema) | db_schema | reference | 2 |  |
| [`dep_grp`](#dep_grp) | Группы подразделений | table | 2 | 1 |
| [`dep_grp_type`](#dep_grp_type) | Виды групп подразделений | reference | 2 | 1 |
| [`dep_grp_type_defuser`](#dep_grp_type_defuser) | Пользователи по умолчанию | table | 2 |  |
| [`dep_grp_user`](#dep_grp_user) | Сотрудники в группе подразделений | table | 2 |  |
| [`deps`](#deps) | Отделы | reference | 25 |  |
| [`deps_branch`](#deps_branch) | Филиалы | table | 2 |  |
| [`deps_head`](#deps_head) | Руководители подразделения | table | 2 |  |
| [`detail_queries`](#detail_queries) | Запросы детализации | reference | 9 | 1 |
| [`detail_query_field`](#detail_query_field) | Поля запросов | reference | 3 |  |
| [`details`](#details) | Детализации | reference | 5 | 1 |
| [`di_ch_procs`](#di_ch_procs) | Процедуры в канале | reference | 5 |  |
| [`di_ch_types`](#di_ch_types) | Типы каналов | reference | 5 |  |
| [`di_chs`](#di_chs) | Каналы рассылок | reference | 32 | 1 |
| [`di_procs`](#di_procs) | Процедуры обработки | reference | 4 |  |
| [`di_providers`](#di_providers) | Провайдеры | reference | 7 |  |
| [`di_sms_log`](#di_sms_log) | SMS logs | table | 4 |  |
| [`di_template_files`](#di_template_files) | Di Template Files | reference | 4 |  |
| [`di_templates`](#di_templates) | di_templates | reference | 9 |  |
| [`dirs`](#dirs) | Директории | reference | 17 |  |
| [`division`](#division) | Дивизион | reference | 2 |  |
| [`doc_numerators`](#doc_numerators) | Нумератор документов по складу | reference | 10 |  |
| [`doc_templates`](#doc_templates) | Шаблоны документов | reference | 4 |  |
| [`domain_param_values`](#domain_param_values) | Параметры доменов | reference | 5 |  |
| [`domains`](#domains) | Домены | reference | 3 | 1 |
| [`eds_r_profile_type`](#eds_r_profile_type) | Вид ЭЦП | reference | 2 |  |
| [`eds_row`](#eds_row) | ЭЦП по документу | table | 18 |  |
| [`email_inbox_logs`](#email_inbox_logs) | Email Inbox Log | table | 10 |  |
| [`email_logs`](#email_logs) | Email Log | document | 9 |  |
| [`email_plan`](#email_plan) | Запланированные E-mail сообщения | table | 6 |  |
| [`emp_gph`](#emp_gph) | Сотрудники ГПХ | reference | 8 |  |
| [`emp_type`](#emp_type) | Вид занятости | reference | 2 |  |
| [`entities`](#entities) | Сущность | reference | 30 | 14 |
| [`entity_acts`](#entity_acts) | Entity Actions | table | 4 |  |
| [`entity_attr_roles`](#entity_attr_roles) | Роли для атрибутов | reference | 5 |  |
| [`entity_attr_uicmps`](#entity_attr_uicmps) | Параметры компонента атрибута | reference | 5 |  |
| [`entity_attr_update_rules`](#entity_attr_update_rules) | Правила обновления атрибутов | reference | 6 |  |
| [`entity_attrs`](#entity_attrs) | Атрибуты сущностей | reference | 49 | 2 |
| [`entity_attrs_ui_event`](#entity_attrs_ui_event) | События атрибутов | table | 3 |  |
| [`entity_cus_attrs`](#entity_cus_attrs) | Поля, определенные пользователем | reference | 22 |  |
| [`entity_event_types`](#entity_event_types) | Entity Event Types | reference | 2 |  |
| [`entity_fk`](#entity_fk) | Foreign Keys | table | 4 | 1 |
| [`entity_fk_attr`](#entity_fk_attr) | Foreign Keys Attrs | table | 4 |  |
| [`entity_grants`](#entity_grants) | Полномочия к сущностям | table | 10 | 1 |
| [`entity_grants_edit_attr`](#entity_grants_edit_attr) | Атрибуты для редактирования | table | 2 |  |
| [`entity_idx`](#entity_idx) | Индексы | table | 4 | 1 |
| [`entity_idx_attr`](#entity_idx_attr) | Атрибуты индекса | table | 3 |  |
| [`entity_idx_type`](#entity_idx_type) | Тип индекса | reference | 3 |  |
| [`entity_module_sql`](#entity_module_sql) | SQL-Ограничение сущности по модулю | table | 2 |  |
| [`entity_type_attrs`](#entity_type_attrs) | entity_type_attrs | reference | 22 |  |
| [`entity_type_pc_block`](#entity_type_pc_block) | Кастомные вставки | table | 4 |  |
| [`entity_types`](#entity_types) | Entity Types | reference | 13 | 3 |
| [`entity_types_pagegen`](#entity_types_pagegen) | Генерировать следующие страницы | table | 6 | 1 |
| [`entity_types_pagegen_b`](#entity_types_pagegen_b) | Блоки в сгенерированной странице типа сущности | table | 5 |  |
| [`entity_ui_blocks`](#entity_ui_blocks) | Блоки в сущности | reference | 11 | 1 |
| [`entity_ui_blocks_n`](#entity_ui_blocks_n) | Элементы внутри UI Блока | table | 7 |  |
| [`entity_ui_blocks_n_t`](#entity_ui_blocks_n_t) | Вид элемента | reference | 2 |  |
| [`entity_validator_types`](#entity_validator_types) | Виды валидации сущности | reference | 2 |  |
| [`entity_validators`](#entity_validators) | Валидаторы | reference | 13 |  |
| [`entity_view_limits`](#entity_view_limits) | Ограничения видимостей | reference | 7 |  |
| [`error_check`](#error_check) | Проверка на ошибки | table | 5 | 1 |
| [`error_check_attr`](#error_check_attr) | Атрибуты для подсветки | table | 2 |  |
| [`error_codes`](#error_codes) | Коды ошибок | reference | 2 |  |
| [`error_logs`](#error_logs) | Логи ошибок | table | 5 |  |
| [`error_rows`](#error_rows) | Ошибки в строках | table | 5 |  |
| [`event_act_bp_ivar_vtypes`](#event_act_bp_ivar_vtypes) | Event Action_process_init_var_value_types | table | 2 |  |
| [`event_act_bp_ivars`](#event_act_bp_ivars) | Event Action Process Init Variables | reference | 6 |  |
| [`event_action_types`](#event_action_types) | Event Action Types | table | 2 |  |
| [`event_actions`](#event_actions) | event_actions | table | 7 |  |
| [`events`](#events) | Events | table | 6 |  |
| [`exp_design`](#exp_design) | Дизайн шаблона экспорта | reference | 4 |  |
| [`exp_result`](#exp_result) | Результат экспорта | table | 4 |  |
| [`exp_temp_srcs`](#exp_temp_srcs) | Источник данных | reference | 2 |  |
| [`exp_templates`](#exp_templates) | Export Templates | reference | 21 | 1 |
| [`exp_templates_user`](#exp_templates_user) | Пользователи, которым доступен шаблон | table | 2 |  |
| [`exp_tmp_acs`](#exp_tmp_acs) | Автосоздание шаблонов | reference | 5 |  |
| [`exp_tmp_ftypes`](#exp_tmp_ftypes) | Типы файлов | reference | 3 |  |
| [`extdbs`](#extdbs) | Внешняя база данных | reference | 4 |  |
| [`file_image_sizes`](#file_image_sizes) | Размеры файлов | table | 5 |  |
| [`file_type_group_types`](#file_type_group_types) | Типы файлов в группе | reference | 4 |  |
| [`file_type_groups`](#file_type_groups) | Группы типов файлов | reference | 2 | 1 |
| [`file_types`](#file_types) | Типы файлов | reference | 5 |  |
| [`files`](#files) | Файлы | reference | 14 | 4 |
| [`files_editing`](#files_editing) | Редактирование | table | 10 |  |
| [`files_eds`](#files_eds) | Электронные цифровые подписи | table | 11 |  |
| [`files_otl`](#files_otl) | Одноразовые ссылки | table | 7 |  |
| [`files_ver`](#files_ver) | Версии файлов | table | 3 |  |
| [`filter_cols`](#filter_cols) | Колонки фильтров | reference | 4 |  |
| [`filter_funcs`](#filter_funcs) | Функции фильтрации | reference | 7 |  |
| [`filter_inputs`](#filter_inputs) | Входы фильтра | reference | 2 |  |
| [`filter_save_user_triggers`](#filter_save_user_triggers) | Триггеры пользовательских фильтров | reference | 4 |  |
| [`filter_save_users`](#filter_save_users) | Пользовательские фильтры | reference | 6 |  |
| [`filter_set_cols`](#filter_set_cols) | Колонки в фильтре | reference | 13 |  |
| [`filter_set_dtl_defrefs`](#filter_set_dtl_defrefs) | Значения в справочнике по умолчанию в фильтре | reference | 4 |  |
| [`filter_set_dtls`](#filter_set_dtls) | Детализации фильтра | reference | 14 |  |
| [`filter_set_users`](#filter_set_users) | Фильтры пользователей | table | 5 |  |
| [`filter_sets`](#filter_sets) | Фильтры | reference | 7 | 2 |
| [`filter_su_tr_vars`](#filter_su_tr_vars) | Переменные триггеров пользовательских фильтров | table | 4 |  |
| [`fods_collab`](#fods_collab) | fods_editor: сеанс совместной правки таблицы | table | 15 |  |
| [`fods_collab_ops`](#fods_collab_ops) | fods_editor: журнал пакетов правок | table | 6 |  |
| [`fodt_collab`](#fodt_collab) | Совместная правка файла (fodt_editor) | table | 13 |  |
| [`fodt_collab_items`](#fodt_collab_items) | Блоки документа при совместной правке | table | 7 |  |
| [`fodt_collab_ops`](#fodt_collab_ops) | Журнал правок при совместной правке | table | 5 |  |
| [`fodt_tpl_sessions`](#fodt_tpl_sessions) | Сеансы и черновики печатных форм (fodt_editor) | table | 9 |  |
| [`fodt_tpl_versions`](#fodt_tpl_versions) | Версии печатных форм (fodt_editor) | table | 4 |  |
| [`global_msg`](#global_msg) | Глобальные сообщения | table | 7 | 1 |
| [`global_msg_tagged`](#global_msg_tagged) | Тегнутые пользователи | table | 4 |  |
| [`holding`](#holding) | Холдинг | reference | 4 |  |
| [`hr_position`](#hr_position) | Должность | reference | 9 |  |
| [`hr_position_family`](#hr_position_family) | Семейство должностей | reference | 3 |  |
| [`hr_position_level`](#hr_position_level) | Уровень должности | reference | 2 |  |
| [`im_types`](#im_types) | im_types | table | 0 |  |
| [`imp_fields`](#imp_fields) | Поля импорта | reference | 6 |  |
| [`imp_task_rows`](#imp_task_rows) | Записи | table | 4 |  |
| [`imp_tasks`](#imp_tasks) | Задачи по импорту | reference | 3 |  |
| [`inagro_division`](#inagro_division) | inagro_division | reference | 5 |  |
| [`inagro_top`](#inagro_top) | Inagro top | reference | 3 | 1 |
| [`inagro_top_greydy`](#inagro_top_greydy) | Грейды inagro top | document | 4 |  |
| [`its_cognos_matrix`](#its_cognos_matrix) | Матрица согласования по доступу в Cognos | reference | 3 |  |
| [`its_contr`](#its_contr) | Табличная часть Сущность №13 | table | 0 |  |
| [`its_d_hr_termination`](#its_d_hr_termination) | Увольнения | its_req | 17 |  |
| [`its_event_type`](#its_event_type) | Вид события | reference | 2 |  |
| [`its_overdue_tasks`](#its_overdue_tasks) | Просроченные задачи | table | 10 |  |
| [`its_pe_item`](#its_pe_item) | Вид груза | reference | 2 |  |
| [`its_pe_ts`](#its_pe_ts) | Тип ТС | reference | 3 |  |
| [`its_r_cli_contract_signplace`](#its_r_cli_contract_signplace) | Место (площадка) подписания договора | reference | 2 |  |
| [`its_r_etks`](#its_r_etks) | Единый тарифно-квалификационный справочник работ | reference | 2 |  |
| [`its_r_out_cover`](#its_r_out_cover) | Шаблон сопроводительного письма | reference | 3 |  |
| [`its_r_staff_working_hours`](#its_r_staff_working_hours) | Режим работы | reference | 4 |  |
| [`its_r_test01`](#its_r_test01) | its_r_test01 | reference | 2 |  |
| [`j_s_plugins`](#j_s_plugins) | Плагины | table | 0 |  |
| [`job_titles`](#job_titles) | Должности | reference | 10 |  |
| [`k2unit_test_accounts`](#k2unit_test_accounts) | Счета | reference | 4 |  |
| [`langs`](#langs) | Языки | reference | 2 |  |
| [`last_password`](#last_password) | Предыдущие пароли | table | 2 |  |
| [`ldap_group_roles`](#ldap_group_roles) | Группы LDAP и Роли | table | 3 |  |
| [`ldap_groups`](#ldap_groups) | Группы LDAP | table | 6 |  |
| [`ldap_person_groups`](#ldap_person_groups) | Группы Персон в LDAP | table | 3 |  |
| [`ldap_persons`](#ldap_persons) | LDAP Персоны | table | 17 |  |
| [`ldaps`](#ldaps) | LDAPs | reference | 10 |  |
| [`list_values`](#list_values) | List Values | reference | 4 |  |
| [`lists`](#lists) | Lists | reference | 2 |  |
| [`locked_rows`](#locked_rows) | Заблокированные записи | table | 3 |  |
| [`login_logs`](#login_logs) | Журнал входа пользователей | table | 6 |  |
| [`login_type`](#login_type) | Тип входа | table | 2 |  |
| [`lowcode`](#lowcode) | Low code | reference | 2 | 1 |
| [`lowcode_n`](#lowcode_n) | Low code example | table | 5 | 1 |
| [`lowcode_n_attr`](#lowcode_n_attr) | Связать с атрибутом | table | 3 |  |
| [`lua_autoloads`](#lua_autoloads) | Автозагрузка LUA | reference | 6 |  |
| [`luas`](#luas) | Luas | reference | 5 |  |
| [`mcp_datatype`](#mcp_datatype) | Типы данных MCP | reference | 2 |  |
| [`mcp_instruction`](#mcp_instruction) | MCP instruction | reference | 3 | 1 |
| [`mcp_instruction_role`](#mcp_instruction_role) | Роли | table | 2 |  |
| [`mcp_log`](#mcp_log) | mcp_log | table | 2 |  |
| [`mcp_method`](#mcp_method) | Методы MCP | reference | 5 | 2 |
| [`mcp_method_input`](#mcp_method_input) | Входные параметры | table | 8 |  |
| [`mcp_method_role`](#mcp_method_role) | Роли MCP метода | table | 3 |  |
| [`mcp_oauth_clients`](#mcp_oauth_clients) | MCP OAuth — Клиенты | table | 5 |  |
| [`mcp_oauth_codes`](#mcp_oauth_codes) | MCP OAuth — Коды авторизации | table | 5 |  |
| [`mcp_oauth_grants`](#mcp_oauth_grants) | MCP OAuth — Разрешения | table | 7 |  |
| [`mcp_oauth_requests`](#mcp_oauth_requests) | MCP OAuth — Запросы авторизации | table | 12 |  |
| [`mcp_oauth_settings`](#mcp_oauth_settings) | MCP OAuth — Настройки | table | 3 |  |
| [`mcp_oauth_test_runs`](#mcp_oauth_test_runs) | MCP OAuth — Тестовые запуски | table | 3 |  |
| [`mcp_oauth_tokens`](#mcp_oauth_tokens) | MCP OAuth — Токены | table | 5 |  |
| [`menus`](#menus) | Menus | reference | 14 | 1 |
| [`modules`](#modules) | Модули | reference | 9 | 1 |
| [`months_cls`](#months_cls) | Месяцы | reference | 3 |  |
| [`nationality`](#nationality) | Национальности | reference | 2 |  |
| [`notifications`](#notifications) | Notifications | document | 11 |  |
| [`notify_term`](#notify_term) | Сроки оповещений | reference | 3 |  |
| [`notify_term_km`](#notify_term_km) | Сроки оповещений по контакт менеджера | reference | 3 |  |
| [`ollama_lua_method`](#ollama_lua_method) | ollama_lua_method | reference | 3 |  |
| [`openssh_private_key`](#openssh_private_key) | openssh_private_key | table | 2 |  |
| [`orgdep`](#orgdep) | Подразделение | reference | 3 |  |
| [`page_card`](#page_card) | Карты страниц | reference | 5 | 1 |
| [`page_card_ds`](#page_card_ds) | Связь с источниками данных | table | 4 | 1 |
| [`page_card_ds_field`](#page_card_ds_field) | Page card datasource fields | reference | 5 |  |
| [`page_cus_block_places`](#page_cus_block_places) | Места для кастомных блоков страниц | reference | 2 |  |
| [`page_cus_blocks`](#page_cus_blocks) | Кастомные вставки в страницу | reference | 7 |  |
| [`page_links`](#page_links) | Ссылки к страницам | reference | 4 |  |
| [`page_menu`](#page_menu) | Меню на странице | reference | 13 | 1 |
| [`page_menu_role`](#page_menu_role) | Меню доступно следующим ролям | table | 3 |  |
| [`page_param_cls`](#page_param_cls) | Классификатор параметров страниц | reference | 3 |  |
| [`page_params`](#page_params) | Параметры страниц | reference | 6 |  |
| [`page_tpls`](#page_tpls) | Шаблоны страниц | reference | 6 |  |
| [`page_type_js`](#page_type_js) | page_type_js | table | 0 |  |
| [`page_types`](#page_types) | Типы страниц | reference | 3 |  |
| [`pages`](#pages) | Страницы | reference | 22 | 4 |
| [`pages_ui_blocks`](#pages_ui_blocks) | Блоки в странице | table | 12 | 1 |
| [`pages_ui_blocks_n`](#pages_ui_blocks_n) | Элементы внутри блока страницы | table | 13 | 2 |
| [`pages_ui_blocks_n_cpv`](#pages_ui_blocks_n_cpv) | Параметры компонента | table | 4 |  |
| [`pages_ui_blocks_n_t`](#pages_ui_blocks_n_t) | Вид элемента | reference | 2 |  |
| [`pages_ui_blocks_n_tpv`](#pages_ui_blocks_n_tpv) | Параметры табличной части | table | 4 |  |
| [`param_ref_value`](#param_ref_value) | Справочник значений | reference | 4 |  |
| [`params`](#params) | Parameters | reference | 10 |  |
| [`password_policy`](#password_policy) | Парольная политика | reference | 13 |  |
| [`password_resets`](#password_resets) | Сбросы паролей | table | 2 |  |
| [`patch_in`](#patch_in) | Принятые патчи | reference | 7 | 1 |
| [`patch_in_obj`](#patch_in_obj) | Объекты принятых патчей | reference | 7 |  |
| [`patch_out`](#patch_out) | Сформированные патчи | reference | 8 | 1 |
| [`patch_out_gitlab`](#patch_out_gitlab) | Выгрузки патчей в GitLab | table | 9 |  |
| [`patch_out_obj`](#patch_out_obj) | Объекты сформированного патча | reference | 7 |  |
| [`persons`](#persons) | Физические лица | table | 7 | 5 |
| [`persons_cert`](#persons_cert) | Сертификаты | table | 6 |  |
| [`persons_edu_type`](#persons_edu_type) | Образование | table | 3 |  |
| [`persons_gr`](#persons_gr) | Гражданство (old) | table | 4 |  |
| [`persons_idcard`](#persons_idcard) | Документы, удостоверяющие личности | table | 4 |  |
| [`persons_marriage`](#persons_marriage) | Свидетельство о заключения брака | table | 3 |  |
| [`pods`](#pods) | pods | table | 6 |  |
| [`portfolio`](#portfolio) | Портфель проектов | reference | 2 | 2 |
| [`portfolio_user`](#portfolio_user) | Участники | table | 2 |  |
| [`project_status`](#project_status) | Статусы проектов | reference | 2 |  |
| [`projects`](#projects) | Проекты | reference | 13 | 2 |
| [`projects_user`](#projects_user) | Участники | table | 2 |  |
| [`projects_workspace`](#projects_workspace) | Доски | table | 11 | 3 |
| [`projects_workspace_mark`](#projects_workspace_mark) | Метки | table | 3 |  |
| [`projects_workspace_tstatus`](#projects_workspace_tstatus) | Статусы задач на доске | table | 6 |  |
| [`projects_workspace_use_type`](#projects_workspace_use_type) | Тип участника | reference | 2 |  |
| [`projects_workspace_users`](#projects_workspace_users) | Участники | table | 3 |  |
| [`projects_workspace_vl`](#projects_workspace_vl) | Ограничения видимости досок | reference | 2 |  |
| [`public_pages`](#public_pages) | Публичные страницы | reference | 3 |  |
| [`qol_docs_ext_accounts`](#qol_docs_ext_accounts) | Корреспонденты | qol_doc_tp | 1 |  |
| [`queries`](#queries) | Запрос | reference | 13 |  |
| [`read_rows`](#read_rows) | Прочитанные строки | table | 4 |  |
| [`recent_rows`](#recent_rows) | Недавние документы | table | 8 |  |
| [`regions`](#regions) | Регионы | reference | 2 |  |
| [`release_notes`](#release_notes) | Релиз ноутс | document | 4 |  |
| [`remote_cis`](#remote_cis) | Удаленные CI | reference | 7 |  |
| [`report_attrs`](#report_attrs) | Атрибуты в отчете | reference | 7 |  |
| [`report_cond_types`](#report_cond_types) | Виды условий в отчетах | reference | 2 |  |
| [`report_entities`](#report_entities) | Выбранные сущности в отчете | reference | 4 | 1 |
| [`report_exp_tpls`](#report_exp_tpls) | Шаблоны экспорта отчета | reference | 7 |  |
| [`report_group_attrs`](#report_group_attrs) | Группируемые поля | reference | 5 |  |
| [`report_page`](#report_page) | Страницы отчётов | table | 8 | 1 |
| [`report_page_role`](#report_page_role) | Роли страницы отчёта | table | 3 |  |
| [`report_params`](#report_params) | Параметры отчета | reference | 9 | 1 |
| [`report_params_cpv`](#report_params_cpv) | Параметры компонента | table | 3 |  |
| [`report_queries`](#report_queries) | Запросы отчетов | reference | 4 |  |
| [`report_summ_attrs`](#report_summ_attrs) | report_summ_attrs | reference | 6 |  |
| [`report_summ_funcs`](#report_summ_funcs) | Суммирующие функции | reference | 3 |  |
| [`report_tabs`](#report_tabs) | Report Tab | reference | 2 |  |
| [`report_types`](#report_types) | Типы отчетов | reference | 6 |  |
| [`reports`](#reports) | Reports | reference | 11 | 6 |
| [`reports_chart`](#reports_chart) | Графики | table | 6 |  |
| [`reports_pivotcol`](#reports_pivotcol) | Колонки Pivot | table | 6 |  |
| [`reserved_word`](#reserved_word) | Зарезервированные слова | reference | 2 |  |
| [`rest_content_types`](#rest_content_types) | rest_content_types | reference | 3 |  |
| [`rest_services`](#rest_services) | rest_services | reference | 18 | 1 |
| [`rest_srv_hdrs`](#rest_srv_hdrs) | Заголовки Сервисов | reference | 10 |  |
| [`restapi_tokens`](#restapi_tokens) | restapi_tokens | reference | 3 |  |
| [`role_menus`](#role_menus) | Role Menus | reference | 4 |  |
| [`role_pages`](#role_pages) | Параметры ролей | reference | 4 |  |
| [`role_params`](#role_params) | Role params | table | 3 |  |
| [`role_queries`](#role_queries) | Запросы ролей | table | 0 |  |
| [`role_rest_services`](#role_rest_services) | Role Rest Services | table | 2 |  |
| [`roles`](#roles) | Роли | reference | 11 | 2 |
| [`roles_canassign`](#roles_canassign) | Может назначать роли | table | 2 |  |
| [`s3bucket`](#s3bucket) | S3 Bucket | reference | 7 |  |
| [`session_var`](#session_var) | Переменные сессий | table | 3 |  |
| [`sex`](#sex) | Пол | reference | 2 |  |
| [`sla`](#sla) | SLA | reference | 8 | 4 |
| [`sla_cnd_pause`](#sla_cnd_pause) | Условие для паузы | table | 5 | 1 |
| [`sla_cnd_pause_value`](#sla_cnd_pause_value) | Значения | table | 2 |  |
| [`sla_cnd_reset`](#sla_cnd_reset) | Условие для сброса | table | 5 | 1 |
| [`sla_cnd_reset_value`](#sla_cnd_reset_value) | Значения | table | 2 |  |
| [`sla_cnd_start`](#sla_cnd_start) | Условие для старта | table | 5 | 1 |
| [`sla_cnd_start_value`](#sla_cnd_start_value) | Значения | table | 2 |  |
| [`sla_cnd_stop`](#sla_cnd_stop) | Условие для остановки | table | 5 | 1 |
| [`sla_cnd_stop_value`](#sla_cnd_stop_value) | Значения | table | 2 |  |
| [`sla_pk`](#sla_pk) | SLA экземпляр | table | 10 |  |
| [`sla_source_type`](#sla_source_type) | Источники SLA | reference | 2 |  |
| [`sla_task`](#sla_task) | Задачи SLA | table | 2 |  |
| [`sla_workflow`](#sla_workflow) | SLA Workflow | reference | 2 | 1 |
| [`sla_workflow_bp`](#sla_workflow_bp) | Запускаемые в SLA Бизнес-процессы | table | 2 |  |
| [`soap`](#soap) | Soap Сервисы | reference | 6 | 2 |
| [`soap_m`](#soap_m) | Методы Soap | reference | 4 | 1 |
| [`soap_xsd`](#soap_xsd) | SOAP XSD | reference | 4 |  |
| [`staff_position`](#staff_position) | Штатная должность | reference | 13 |  |
| [`staff_type`](#staff_type) | Тип персонала | reference | 2 |  |
| [`strenge_passwords`](#strenge_passwords) | Надежность паролей | table | 3 |  |
| [`struct_fields`](#struct_fields) | Поля структур | table | 7 |  |
| [`structs`](#structs) | Structs | table | 2 |  |
| [`table_log_dtls`](#table_log_dtls) | Детализация аудита | table | 4 |  |
| [`table_logs`](#table_logs) | Аудит | table | 7 |  |
| [`table_part_cols`](#table_part_cols) | Колонки в табличной части | reference | 14 | 1 |
| [`table_part_cols_a`](#table_part_cols_a) | Атрибуты в колонке табличной части | table | 12 | 1 |
| [`table_part_cols_a_pv`](#table_part_cols_a_pv) | Параметры атрибута в колонке табличной части | table | 4 |  |
| [`table_part_cols_a_t`](#table_part_cols_a_t) | Вид | reference | 2 |  |
| [`table_part_param_values`](#table_part_param_values) | Настройка параметров табличной части | reference | 5 |  |
| [`table_part_params`](#table_part_params) | Параметры табличных частей | reference | 3 |  |
| [`table_part_types`](#table_part_types) | Виды табличных частей | reference | 5 |  |
| [`table_parts`](#table_parts) | Табличные части | reference | 18 | 3 |
| [`table_parts_cross`](#table_parts_cross) | Кросс-табличные части | table | 2 |  |
| [`table_parts_tp`](#table_parts_tp) | Вложенные табличные части | table | 4 |  |
| [`task_approve_filluser`](#task_approve_filluser) | Заполнить пользователя | reference | 2 |  |
| [`task_approve_res`](#task_approve_res) | Результат согласования | reference | 11 |  |
| [`task_approve_t`](#task_approve_t) | Шаблоны согласований | reference | 5 | 1 |
| [`task_approve_t_event_type`](#task_approve_t_event_type) | Виды событий | reference | 2 |  |
| [`task_approve_t_s`](#task_approve_t_s) | Этапы согласования | table | 42 | 4 |
| [`task_approve_t_s_c`](#task_approve_t_s_c) | Собственные процессы | table | 13 |  |
| [`task_approve_t_s_event`](#task_approve_t_s_event) | События | table | 3 |  |
| [`task_approve_t_s_roles`](#task_approve_t_s_roles) | Роли | table | 3 |  |
| [`task_approve_t_s_rt`](#task_approve_t_s_rt) | Вид ответственного | reference | 2 |  |
| [`task_approve_t_s_term`](#task_approve_t_s_term) | Интервалы оповещения | table | 2 |  |
| [`task_approve_type`](#task_approve_type) | Тип согласования | reference | 2 |  |
| [`task_hst`](#task_hst) | История по задачам | table | 9 |  |
| [`task_prior`](#task_prior) | Приоритет задачи | reference | 3 |  |
| [`task_repeat_times`](#task_repeat_times) | Повторы и периоды для задачи | reference | 4 |  |
| [`task_staff`](#task_staff) | Должностные лица | reference | 9 |  |
| [`task_statuses`](#task_statuses) | Статусы задач | reference | 8 |  |
| [`task_types`](#task_types) | Виды задач | reference | 6 |  |
| [`tasks`](#tasks) | tasks | reference | 77 | 4 |
| [`tasks_checklists`](#tasks_checklists) | Чек листы | table | 3 | 1 |
| [`tasks_checklists_checks`](#tasks_checklists_checks) | Подзадачи | table | 4 |  |
| [`tasks_files`](#tasks_files) | Файлы | table | 2 |  |
| [`tasks_fyi`](#tasks_fyi) | На ознакомление | table | 4 |  |
| [`tasks_task`](#tasks_task) | Подзадачи | table | 3 |  |
| [`template_funcs`](#template_funcs) | Функции для шаблонов | reference | 4 |  |
| [`tests_sla_req_stat`](#tests_sla_req_stat) | Статус запроса | reference | 2 |  |
| [`translates`](#translates) | Translates | reference | 9 |  |
| [`trash`](#trash) | Корзина | table | 2 |  |
| [`trello_backgrounds`](#trello_backgrounds) | Обложки для карточек | reference | 6 |  |
| [`trello_backgrounds_work`](#trello_backgrounds_work) | Задний фон для досок | reference | 6 |  |
| [`twofa`](#twofa) | twofa | table | 4 |  |
| [`ui_attr_event`](#ui_attr_event) | Виды событий атрибутов | reference | 2 |  |
| [`ui_block_tpl`](#ui_block_tpl) | Шаблоны UI-Блоков | reference | 6 |  |
| [`ui_card`](#ui_card) | UI Cards | reference | 3 | 1 |
| [`ui_card_ds`](#ui_card_ds) | Источники данных | table | 2 | 1 |
| [`ui_card_ds_field`](#ui_card_ds_field) | UI Card Datasource field | reference | 3 |  |
| [`ui_chart`](#ui_chart) | Графики | reference | 6 |  |
| [`ui_chart_tpl`](#ui_chart_tpl) | Шаблон диаграммы | reference | 3 |  |
| [`ui_code_param`](#ui_code_param) | Параметры | table | 7 |  |
| [`ui_code_templates`](#ui_code_templates) | Шаблоны кодирования | reference | 3 |  |
| [`ui_code_wizard`](#ui_code_wizard) | Code Wizard | reference | 4 | 1 |
| [`ui_code_wizard_lang`](#ui_code_wizard_lang) | Wizard language | reference | 2 |  |
| [`ui_comp_params`](#ui_comp_params) | Параметры компонентов | reference | 7 |  |
| [`ui_comp_toolbox`](#ui_comp_toolbox) | Компоненты в инструментах | reference | 8 |  |
| [`ui_component_data_types`](#ui_component_data_types) | Компоненты для типов данных | reference | 4 |  |
| [`ui_components`](#ui_components) | Components | reference | 14 | 1 |
| [`ui_containers`](#ui_containers) | Containers | reference | 3 |  |
| [`ui_icon`](#ui_icon) | UI Icons | reference | 6 |  |
| [`ui_icon_group`](#ui_icon_group) | Группы иконок | reference | 2 |  |
| [`ui_icon_type`](#ui_icon_type) | Виды иконок | reference | 2 |  |
| [`ui_peopleavatar`](#ui_peopleavatar) | UI People Avatar | reference | 9 |  |
| [`ui_quick_action`](#ui_quick_action) | Быстрые действия | reference | 5 | 1 |
| [`ui_quick_action_role`](#ui_quick_action_role) | Быстрые действия ролей | table | 2 |  |
| [`ui_widths`](#ui_widths) | Ширина | reference | 3 |  |
| [`user_cont`](#user_cont) | Контактная информация | table | 13 |  |
| [`user_dep`](#user_dep) | Подразделения пользователя | table | 2 |  |
| [`user_devices`](#user_devices) | Устройства пользователей | reference | 5 |  |
| [`user_file`](#user_file) | Файлы пользователя | reference | 5 |  |
| [`user_folder`](#user_folder) | Папки пользователя | reference | 3 |  |
| [`user_module_dev`](#user_module_dev) | Разработчик модулей | reference | 4 |  |
| [`user_params`](#user_params) | user_params | table | 3 |  |
| [`user_push_logs`](#user_push_logs) | Пуш уведомления пользователей | reference | 5 |  |
| [`user_roles`](#user_roles) | User's roles | table | 4 |  |
| [`user_session`](#user_session) | Сессия пользователя | table | 3 |  |
| [`user_stat`](#user_stat) | Статусы сотрудников | reference | 3 |  |
| [`user_vars`](#user_vars) | User vars | reference | 4 |  |
| [`users`](#users) | Users | reference | 65 | 9 |
| [`users_alternate`](#users_alternate) | Заместители | table | 5 |  |
| [`users_companies`](#users_companies) | Карточка сотрудника | table | 27 | 1 |
| [`users_companies_discip`](#users_companies_discip) | Дисциплинарные взыскания | table | 7 |  |
| [`users_diff_dep`](#users_diff_dep) | Подчинённые | table | 2 |  |
| [`users_group`](#users_group) | Группы пользователей | reference | 3 | 1 |
| [`users_group_tp`](#users_group_tp) | Пользователи в группе | table | 2 |  |
| [`users_loginas`](#users_loginas) | Переключения | table | 2 |  |
| [`users_project`](#users_project) | Проекты | table | 2 |  |
| [`users_type`](#users_type) | Тип пользователя | reference | 2 |  |
| [`value_backups`](#value_backups) | Резервные копии данных | document | 7 |  |
| [`websocket_scripts`](#websocket_scripts) | Скрипты Web Socket | reference | 4 |  |
| [`white_email_list`](#white_email_list) | Белый список E-mail | reference | 2 |  |
| [`widget_autoloads`](#widget_autoloads) | Автозагружаемые виджеты | reference | 4 |  |
| [`widgets`](#widgets) | Виджеты | reference | 7 |  |
| [`work_type`](#work_type) | Вид занятости | reference | 2 |  |

### BPMS — бизнес-процессы (58)

| Таблица | Наименование | Тип | Полей | ТЧ |
|---|---|---|---|---|
| [`bp_actor_types`](#bp_actor_types) | Actor Types | reference | 2 |  |
| [`bp_actors`](#bp_actors) | BP Actors | reference | 8 |  |
| [`bp_at_langs`](#bp_at_langs) | Язык программирования | reference | 4 |  |
| [`bp_at_usertasks`](#bp_at_usertasks) | AT User Tasks | reference | 4 |  |
| [`bp_at_ut_vars`](#bp_at_ut_vars) | Переменные | reference | 5 |  |
| [`bp_ats`](#bp_ats) | Auto Tests | reference | 3 | 1 |
| [`bp_instances`](#bp_instances) | Журнал процессов | reference | 18 | 2 |
| [`bp_instances_arc`](#bp_instances_arc) | Журнал процессов (архив) | reference | 18 |  |
| [`bp_point_action_types`](#bp_point_action_types) | BP Point Action Types | table | 3 |  |
| [`bp_point_css_classes`](#bp_point_css_classes) | Point Css Classes | reference | 3 |  |
| [`bp_point_datamaps`](#bp_point_datamaps) | Сопоставление переменных | table | 9 |  |
| [`bp_point_jrn_vars`](#bp_point_jrn_vars) | BP переменные в журнале | table | 3 |  |
| [`bp_point_jrns`](#bp_point_jrns) | BP Point Journal | table | 4 |  |
| [`bp_point_scripts`](#bp_point_scripts) | BP Point Scripts | table | 2 |  |
| [`bp_point_sf_output_vars`](#bp_point_sf_output_vars) | Bind Переменных в переходах | table | 4 |  |
| [`bp_point_sfs`](#bp_point_sfs) | Переходы задач | table | 4 |  |
| [`bp_point_sub_types`](#bp_point_sub_types) | BP Point Sub Types | reference | 2 |  |
| [`bp_point_types`](#bp_point_types) | BP Point Types | reference | 5 |  |
| [`bp_point_vars`](#bp_point_vars) | BP Point Variables | reference | 13 |  |
| [`bp_point_waits`](#bp_point_waits) | Ожидания в точках | document | 7 |  |
| [`bp_points`](#bp_points) | BP Points | reference | 49 | 5 |
| [`bp_points_cus_block_places`](#bp_points_cus_block_places) | Места для кастомных блоков UserTask | reference | 2 |  |
| [`bp_points_cus_blocks`](#bp_points_cus_blocks) | Кастомные вставки в UserTasks | table | 5 |  |
| [`bp_points_ui_blocks`](#bp_points_ui_blocks) | UI Блоки внутри формы точки процесса | table | 10 | 1 |
| [`bp_points_ui_blocks_n`](#bp_points_ui_blocks_n) | Элементы блока формы процесса | table | 11 | 1 |
| [`bp_points_ui_blocks_n_cpv`](#bp_points_ui_blocks_n_cpv) | Параметры переменной | table | 4 |  |
| [`bp_points_ui_blocks_n_t`](#bp_points_ui_blocks_n_t) | Типы элементов в блоке | reference | 2 |  |
| [`bp_process_actors`](#bp_process_actors) | BP Process Actors | reference | 5 |  |
| [`bp_process_email_tpls`](#bp_process_email_tpls) | Email шаблоны для процессов | table | 5 |  |
| [`bp_process_form_types`](#bp_process_form_types) | Типы форм процессов | reference | 2 |  |
| [`bp_process_form_vars`](#bp_process_form_vars) | Переменные в форме бизнес-процесса | table | 2 |  |
| [`bp_process_forms`](#bp_process_forms) | Формы процесса | reference | 5 |  |
| [`bp_process_roles`](#bp_process_roles) | Process Roles | reference | 5 |  |
| [`bp_process_type_vars`](#bp_process_type_vars) | Переменные в типах процессов | table | 11 |  |
| [`bp_process_types`](#bp_process_types) | BP Process Types | reference | 3 | 1 |
| [`bp_process_var_uicmp`](#bp_process_var_uicmp) | Настройка компонента переменной процесса | reference | 5 |  |
| [`bp_process_vars`](#bp_process_vars) | BP Business Process Variables | table | 17 |  |
| [`bp_processes`](#bp_processes) | Бизнес-процессы | reference | 22 | 5 |
| [`bp_processes_file_example`](#bp_processes_file_example) | Примеры файлов | table | 4 |  |
| [`bp_rule`](#bp_rule) | Бизнес-правила | reference | 3 | 1 |
| [`bp_rule_ca`](#bp_rule_ca) | Условия и действия | table | 7 |  |
| [`bp_script_types`](#bp_script_types) | BP Script Types | reference | 2 |  |
| [`bp_scripts`](#bp_scripts) | BP Scripts | table | 4 |  |
| [`bp_sequence_flows`](#bp_sequence_flows) | Переходы | table | 7 |  |
| [`bp_task_actors`](#bp_task_actors) | Исполнители задачи бизнес-процесса | table | 2 |  |
| [`bp_task_auto_closes`](#bp_task_auto_closes) | Задачи, автоматически закрывают друг друга | table | 2 |  |
| [`bp_task_start_events`](#bp_task_start_events) | События при старте задач | reference | 5 |  |
| [`bp_tasks`](#bp_tasks) | BP Tasks | table | 14 | 1 |
| [`bp_tasks_arc`](#bp_tasks_arc) | BP Tasks (Архив) | table | 14 |  |
| [`bp_ut_tpls`](#bp_ut_tpls) | Шаблоны UserTasks | reference | 6 |  |
| [`bp_wsdls`](#bp_wsdls) | BP WSDLs | table | 4 |  |
| [`brm_rule_cols`](#brm_rule_cols) | Условия в правиле | reference | 8 |  |
| [`brm_rule_params`](#brm_rule_params) | Параметры БП | reference | 5 |  |
| [`brm_rule_rows`](#brm_rule_rows) | Варианты в правилах | reference | 5 |  |
| [`brm_rule_values`](#brm_rule_values) | Значения в правилах | table | 7 |  |
| [`brm_rules`](#brm_rules) | BRM Rules | table | 5 |  |
| [`mcp_object`](#mcp_object) | Объекты | reference | 2 | 1 |
| [`mcp_object_attr`](#mcp_object_attr) | Атрибуты | table | 8 |  |

## 6. Описание таблиц

Системные колонки (`id`, `sys$uuid`, `in$trash`, `created_at`, `created_by`, `updated_at`, `updated_by`) в таблицах полей не повторяются — см. раздел 2.


### Модуль CORE


<a id="acc_cls"></a>
#### `acc_cls` — Классификатор счетов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |

**Табличные части:** `acc_cls_attrs` → `acc_cls_attrs`.`acc_cls_id` (Атрибуты)

**На неё ссылаются:** `acc_cls_attrs.acc_cls_id`, `acc_move_acc_cls.acc_cls_id`, `acc_posts.cls_id`, `bp_process_type_vars.is_input`

<a id="acc_cls_attrs"></a>
#### `acc_cls_attrs` — Атрибуты классификатора счета

*модуль `core`; тип `reference`; родитель `acc_cls` по `acc_cls_id`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `acc_cls_id` | reference | [`acc_cls`](#acc_cls) | Классификатор счета |  |
| `entity_link_id` | reference | [`entities`](#entities) | Связанная сущность |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `len` | integer |  | Длина |  |
| `nn` | integer |  | Порядок |  |

<a id="acc_datas"></a>
#### `acc_datas` — Наборы данных для заполнения аналитики

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `query` | longtext |  | Запрос |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `entity_id` | reference | [`entities`](#entities) | Entity |  |

**На неё ссылаются:** `acc_posts.data_id`

<a id="acc_move_acc_cls"></a>
#### `acc_move_acc_cls` — acc_move_acc_cls

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `acc_cls_id` | reference | [`acc_cls`](#acc_cls) | Классификатор |  |
| `move_id` | reference | [`acc_moves`](#acc_moves) | Move |  |

<a id="acc_moves"></a>
#### `acc_moves` — acc_moves

*модуль `core`; тип `document`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `entity_id` | reference | [`entities`](#entities) | Entity |  |
| `entity_pk` | integer |  | Entity PK |  |
| `posted` | boolean |  | Проведен |  |
| `move_id` | reference | [`acc_moves`](#acc_moves) | Движение |  |

**На неё ссылаются:** `acc_move_acc_cls.move_id`, `acc_moves.move_id`, `bp_point_waits.move_id`, `email_logs.move_id`, `notifications.move_id`, `value_backups.move_id`

<a id="acc_oper_posts"></a>
#### `acc_oper_posts` — Проводки в операции

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `oper_id` | reference | [`acc_opers`](#acc_opers) | Операция |  |
| `post_id` | reference | [`acc_posts`](#acc_posts) | Проводка |  |
| `ignore_errors` | boolean |  | Игнорировать ошибки |  |

<a id="acc_opers"></a>
#### `acc_opers` — Операции

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `entity_id` | reference | [`entities`](#entities) | Entity | R |

**Табличные части:** `acc_opers_posts` → `acc_oper_posts`.`oper_id` (Проводки в операции)

**На неё ссылаются:** `acc_oper_posts.oper_id`

<a id="acc_posts"></a>
#### `acc_posts` — Проводки

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `data_id` | reference | [`acc_datas`](#acc_datas) | Данные |  |
| `cls_id` | reference | [`acc_cls`](#acc_cls) | Классификатор |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `is_minus` | boolean |  | Списание |  |

**На неё ссылаются:** `acc_oper_posts.post_id`

<a id="accounts"></a>
#### `accounts` — Контрагенты

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `is_nds` | boolean |  | Плательщик НДС |  |
| `title` | varchar |  | Имя/Название |  |
| `bin` | varchar |  | BIN |  |
| `code` | varchar |  | Код | UO |
| `kpp` | varchar |  | KPP |  |
| `fullname` | varchar |  | Полное имя |  |
| `address_fiz` | varchar |  | Адрес фактический |  |
| `address_jur` | varchar |  | Юридический адрес |  |
| `is_apt` | boolean |  | ЯвляетсяАТП |  |
| `is_provider` | boolean |  | Поставщик? |  |
| `bday` | date |  | Дата рождения |  |
| `vk` | varchar |  | VK Profile |  |
| `facebook` | varchar |  | Facebook |  |
| `img_file_id` | reference | [`files`](#files) | Картинка |  |
| `bank_reg_at` | timestamp |  | Дата регистрации в банке |  |
| `company_work_id` | reference | [`accounts`](#accounts) | Компания-работодатель |  |
| `manager_id` | reference | [`users`](#users) | Персональный менеджер |  |
| `iin` | varchar |  | ИИН |  |
| `bank_code` | varchar |  | Код в банковской системе |  |
| `mon_income` | integer |  | Ежемесячный доход |  |
| `is_autogen` | boolean |  | Автосоздан |  |
| `name1` | varchar |  | Фамилия |  |
| `name2` | varchar |  | Имя |  |
| `name3` | varchar |  | Отчество |  |
| `dep_id` | reference | [`deps`](#deps) | Отдел |  |
| `is_deleted` | boolean |  | Удален? |  |
| `stamp_file_id` | reference | [`files`](#files) | Печать |  |
| `parent_id` | reference | [`accounts`](#accounts) | Родительский |  |
| `imp_task_row_id` | reference | [`imp_task_rows`](#imp_task_rows) | Идентификатор импортируемой записи |  |
| `offer_file_id` | reference | [`files`](#files) | Ссылка КП лого |  |
| `x_lat` | double |  | Латитуда |  |
| `x_lon` | double |  | lon |  |
| `x_retail_point_count` | integer |  | Количество Розничных точек |  |
| `x_branch_count` | integer |  | Количество филиалов |  |
| `avatar_url` | varchar |  | Аватар |  |
| `x_vk` | varchar |  | VK |  |
| `x_facebook` | varchar |  | Facebook |  |
| `x_website` | varchar |  | Веб сайт |  |
| `x_ext_id` | varchar |  | Код внешней системы |  |
| `hirer` | varchar |  | Работадатель |  |
| `jobtitle` | varchar |  | Должность |  |
| `all_phones` | varchar |  | Все телефоны |  |
| `all_emails` | varchar |  | Все email |  |
| `one_parent_id` | reference | [`accounts`](#accounts) | Один родительский контрагент |  |
| `stamp_file_url` | varchar |  | Печать |  |
| `offer_file_url` | varchar |  | Ссылка КП |  |
| `kbe` | varchar |  | Код бенефициара |  |
| `knp` | varchar |  | Код назначения платежа |  |
| `x_instagram` | varchar |  | Instagram |  |
| `x_company_title` | varchar |  | Название компании |  |
| `x_bin` | varchar |  | БИН компании |  |
| `x_address` | varchar |  | Адрес компании |  |
| `address` | varchar |  | Адрес |  |
| `company` | varchar |  | Компания |  |
| `x_company` | varchar |  | Название компании |  |
| `utm_source` | varchar |  |  |  |
| `utm_campaign` | varchar |  | Кампания |  |
| `utm_medium` | varchar |  |  |  |
| `utm_content` | varchar |  |  |  |
| `utm_term` | varchar |  |  |  |
| `x_city` | reference | [`cities`](#cities) | Город |  |
| `x_x_phone` | varchar |  | Телефон |  |
| `x_phone` | varchar |  | Телефон |  |
| `x_from` | varchar |  | От |  |
| `x_email` | varchar |  | Email |  |
| `x_company_phone` | varchar |  | Телефон компании |  |
| `hirer_bin` | varchar |  | БИН Работодателя |  |
| `provide_at_hirer_info` | timestamp |  | Дата предост. инф. о раб |  |
| `x_test123` | varchar |  | Test123 |  |
| `ind_discount` | double |  | Индивидуальная скидка |  |
| `x_mobapp_installed` | boolean |  | Мобильное приложение |  |
| `x_oo_pref` | varchar |  | Префикс онлайн офиса |  |
| `head_user_id` | reference | [`users`](#users) | Руководитель |  |
| `nds_date` | date |  | Дата регистрации НДС |  |
| `nds_num` | varchar |  | Номер свидетельства НДС |  |
| `nds_ser` | varchar |  | Серия НДС |  |

**На неё ссылаются:** `accounts.company_work_id`, `accounts.one_parent_id`, `accounts.parent_id`, `di_templates.test_account_id`, `qol_docs_ext_accounts.account_id`, `users.account_id`

<a id="admin_menu"></a>
#### `admin_menu` — Меню администратора

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `nn` | integer |  | Порядок |  |
| `icon_value` | varchar |  | Icon value |  |
| `color` | varchar |  | Color |  |
| `icon_svg_id` | reference | [`cms_svg`](#cms_svg) | Icon SVG |  |

**Табличные части:** `admin_menu_item` → `admin_menu_item`.`admin_menu_id` (Пункты меню)

**На неё ссылаются:** `admin_menu_item.admin_menu_id`

<a id="admin_menu_item"></a>
#### `admin_menu_item` — Пункты меню

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `admin_menu_id` | reference | [`admin_menu`](#admin_menu) | Меню администратора |  |
| `code` | varchar |  | Код | RO |
| `title` | varchar |  | Название | R |
| `nn` | integer |  | Порядок | R |
| `page_id` | reference | [`pages`](#pages) | Страница |  |
| `icon_value` | varchar |  | Icon Value |  |
| `color` | varchar |  | Color |  |
| `angular_page` | boolean |  | Открывать ангуляр страницу |  |
| `icon_svg_id` | reference | [`cms_svg`](#cms_svg) | Icon SVG |  |

<a id="adr_type"></a>
#### `adr_type` — Тип адреса

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `companies_adr.type_id`

<a id="ai_prompt"></a>
#### `ai_prompt` — AI Prompts

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

<a id="angular_menu"></a>
#### `angular_menu` — Меню для Angular

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `url` | varchar |  | URL |  |
| `place_id` | reference | [`angular_menu_place`](#angular_menu_place) | Местоположение |  |
| `is_public` | boolean |  | Публичный доступ |  |
| `nn` | integer |  | Порядок |  |
| `icon` | varchar |  | Класс Иконки |  |
| `is_disabled` | boolean |  | Выключить меню |  |
| `parent_id` | reference | [`angular_menu`](#angular_menu) | Верхнее меню |  |
| `icon_value` | varchar |  | Значение иконки |  |
| `bp_process_id` | reference | [`bp_processes`](#bp_processes) | Запускать бизнес-процесс |  |

**Табличные части:** `angular_menu_role` → `angular_menu_role`.`angular_menu_id` (Роли для Angular)

**На неё ссылаются:** `angular_menu.parent_id`, `angular_menu_role.angular_menu_id`, `page_menu.angular_menu_id`

<a id="angular_menu_place"></a>
#### `angular_menu_place` — Местоположение меню

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `angular_menu.place_id`

<a id="angular_menu_role"></a>
#### `angular_menu_role` — Роли для Angular

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `angular_menu_id` | reference | [`angular_menu`](#angular_menu) | Меню для Angular |  |
| `role_id` | reference | [`roles`](#roles) | Роль |  |

<a id="angular_widget"></a>
#### `angular_widget` — Angular Widgets

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |
| `angular_template` | longtext |  | Шаблон Angular |  |
| `angular_json` | longtext |  | Логика Angular |  |

**На неё ссылаются:** `companies.angular_index_widget_id`, `pages.angular_widget_id`

<a id="api_groups"></a>
#### `api_groups` — Группы API

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `apis.group_id`

<a id="apis"></a>
#### `apis` — Справочник по API

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `proc` | varchar |  | Процедура | U |
| `dscr` | text |  | Описание |  |
| `example` | text |  | Шаблон |  |
| `out_cnt` | integer |  | Количество исходящих параметров | F |
| `group_id` | reference | [`api_groups`](#api_groups) | Группа |  |
| `code` | varchar |  | Код | UO |

**Табличные части:** `apis_in` → `apis_in`.`apis_id` (Входящие параметры); `apis_out` → `apis_out`.`apis_id` (Исходящие параметры)

**На неё ссылаются:** `apis_in.apis_id`, `apis_out.apis_id`

<a id="apis_in"></a>
#### `apis_in` — Входящие параметры

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `apis_id` | reference | [`apis`](#apis) | Справочник по API |  |
| `nn` | integer |  | Порядок |  |
| `title` | longtext |  | Описание |  |
| `recomm` | longtext |  | Рекомендации по заполнению |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |

<a id="apis_out"></a>
#### `apis_out` — Исходящие параметры

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `apis_id` | reference | [`apis`](#apis) | Справочник по API |  |
| `nn` | integer |  | Порядок |  |
| `title` | longtext |  | Описание |  |
| `recomm` | longtext |  | Рекомендации по заполнению |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |

<a id="auth_profiles"></a>
#### `auth_profiles` — Профиль авторизации

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `auth_tokens.profile_id`

<a id="auth_tokens"></a>
#### `auth_tokens` — Токены входа

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `token` | varchar |  | Токен | F |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `expire_at` | timestamp |  | Истекает в |  |
| `system` | varchar |  | System |  |
| `reusable` | boolean |  | Переиспользовать |  |
| `profile_id` | reference | [`auth_profiles`](#auth_profiles) | Профиль |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `url` | varchar |  | Ссылка | F |

<a id="biz_region"></a>
#### `biz_region` — Бизнес регион

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `is_delete` | boolean |  | Пометка на удаление |  |
| `parent_id` | reference | [`biz_region`](#biz_region) | Родитель |  |

**На неё ссылаются:** `biz_region.parent_id`

<a id="bp_instance_debug"></a>
#### `bp_instance_debug` — Отладка инстанции

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `instance_id` | integer |  | Инстанция |  |

<a id="changed_rows"></a>
#### `changed_rows` — Измененные объекты

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_pk` | varchar |  | Entity PK |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `title` | longtext |  | Наименование | F |

<a id="cities"></a>
#### `cities` — Населенные пункты

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `ext_ucode` | varchar |  | Ext UCode | U |
| `tz` | integer |  | Часовой пояс |  |
| `region_id` | reference | [`regions`](#regions) | Регион/Область |  |

**На неё ссылаются:** `accounts.x_city`, `deps.city_id`, `users.city_id`

<a id="cms_css"></a>
#### `cms_css` — CMS CSS

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `css` | longtext |  | CSS |  |

<a id="cms_js"></a>
#### `cms_js` — CMS JS

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `url` | varchar |  | Ссылка | F |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `js` | longtext |  | JavaScript |  |

<a id="cms_mp"></a>
#### `cms_mp` — Мастер страницы CMS

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `template` | longtext |  | Шаблон |  |
| `url` | varchar |  | Ссылка |  |
| `url_goto` | varchar |  | Открыть | F |

**На неё ссылаются:** `cms_p.mp_id`

<a id="cms_p"></a>
#### `cms_p` — CMS страницы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `mp_id` | reference | [`cms_mp`](#cms_mp) | Мастер страница |  |
| `content` | longtext |  | Content | R |
| `dyn_data` | boolean |  | Динамические данные |  |
| `dyn_script` | longtext |  | Скрипт динамических данных |  |
| `url` | varchar |  | Ссылка | F |
| `percent` | integer |  | Готовность страницы |  |
| `dscr` | text |  | Описание |  |

**Табличные части:** `cms_p_editor` → `cms_p_editor`.`cms_p_id` (Редакторы)

**На неё ссылаются:** `cms_p_editor.cms_p_id`

<a id="cms_p_editor"></a>
#### `cms_p_editor` — Редакторы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `cms_p_id` | reference | [`cms_p`](#cms_p) | Страница |  |

<a id="cms_svg"></a>
#### `cms_svg` — CMS SVG

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `svg` | longtext |  | SVG |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `admin_menu.icon_svg_id`, `admin_menu_item.icon_svg_id`

<a id="companies"></a>
#### `companies` — Организации

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование | R |
| `bin` | varchar |  | БИН | U |
| `is_provider` | boolean |  | Является поставщиком |  |
| `is_customer` | boolean |  | Является заказчиком |  |
| `parent_id` | reference | [`companies`](#companies) | Дочерняя организация |  |
| `prefix` | varchar |  | Префикс |  |
| `in_num` | integer |  | Порядковый номер для входящих |  |
| `out_num` | integer |  | Порядковый номер для исходящих |  |
| `prikaz_num` | integer |  | Порядковый номер для приказов |  |
| `is_auto_inreg` | boolean |  | Автоматическая регистрация входящей корреспонденции |  |
| `is_auto_outreg` | boolean |  | Автоматическая регистрация исходящей корреспонденции |  |
| `is_delete` | boolean |  | Пометка удаления |  |
| `dont_use` | boolean |  | Не использовать |  |
| `noqr_out` | boolean |  | Не добавлять QR код к внешним документам |  |
| `idx` | varchar |  | Индекс для нумерации |  |
| `leader_iin` | varchar |  | ИИН Основателя |  |
| `leader_name1` | varchar |  | Фамилия основателя |  |
| `leader_name2` | varchar |  | Имя основателя | R |
| `leader_name3` | varchar |  | Отчество основателя |  |
| `leader_bday` | date |  | Дата рождения основателя |  |
| `leader_staff_position` | varchar |  | Должность основателя |  |
| `superviser` | reference | [`users`](#users) | Директор Департамента |  |
| `angular_index_widget_id` | reference | [`angular_widget`](#angular_widget) | Основной Виджет Angular |  |
| `leader_staff_position_kk` | varchar |  | Должность основателя на казахском |  |
| `leader_staff_position_ru` | varchar |  | Должность основателя на русском |  |
| `cat_id` | reference | [`companies_cat`](#companies_cat) | Категория |  |
| `address_ru` | varchar |  | Адрес | R |
| `address_kz` | varchar |  | Адрес на каз |  |
| `rnn` | varchar |  | РНН |  |
| `header_file_id` | reference | [`files`](#files) | Картинка в заголовке |  |
| `stamp_file_id` | reference | [`files`](#files) | Stamp File |  |
| `leader_shortname` | varchar |  | Краткое имя руководителя |  |
| `hr_payroll_companies_bank_id` | reference | [`companies_bank`](#companies_bank) | Расчетный счет для зачисления заработной платы |  |
| `its_r_esf_profile_id` | reference | `its_r_esf_profile` | Профиль ESF.GOV.KZ |  |
| `kbe` | varchar |  | КБе |  |
| `title_kk_full` | varchar |  | Полное наименование на казахском языке |  |
| `title_ru_full` | varchar |  | Полное наименование на русском языке |  |
| `files` | jsonb |  | Файлы |  |
| `pe_kato_id` | reference | `its_pe_kato` | КАТО |  |
| `gz_profile_id` | reference | `gz_profile` | GZ Profile |  |
| `main_dep_id` | reference | [`deps`](#deps) | Главное подразделение |  |

**Табличные части:** `companies_registrator` → `companies_registrator`.`companies_id` (Регистраторы организации); `its_company_contacts_tp` → `its_company_contacts`.`companies_id` (Контактная информация компании); `its_dop_rekvizity_company` → `its_dop_rekvizity_company`.`companies_id` (Доп. реквезиты); `companies_adr` → `companies_adr`.`companies_id` (Адреса компаний); `companies_founder` → `companies_founder`.`companies_id` (Учредители компании); `companies_cont` → `companies_cont`.`companies_id` (Контакты); `companies_taxreg` → `companies_taxreg`.`companies_id` (Регистрация в налоговом органе); `companies_taxbenef` → `companies_taxbenef`.`companies_id` (Налоговые льготы); `companies_nds` → `companies_nds`.`companies_id` (Постановка на учет НДС); `companies_bank` → `companies_bank`.`companies_id` (Банковские реквизиты); `companies_workspace` → `companies_workspace`.`companies_id` (Рабочее место)

**На неё ссылаются:** `companies.parent_id`, `companies_adr.companies_id`, `companies_bank.companies_id`, `companies_branch.company_id`, `companies_cont.companies_id`, `companies_founder.companies_id`, `companies_nds.companies_id`, `companies_registrator.companies_id`, `companies_taxbenef.companies_id`, `companies_taxreg.companies_id`, `companies_template.companies_id`, `companies_workspace.companies_id`, `deps.company_id`, `emp_gph.company_id`, `its_d_hr_termination.company_id`, `staff_position.company_id`, `task_staff.company_id`, `users.company_id`, `users_companies.company_id`

<a id="companies_adr"></a>
#### `companies_adr` — Адреса компаний

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_id` | reference | [`companies`](#companies) | Организации |  |
| `office` | varchar |  | Офис/квартира | R |
| `post_index` | varchar |  | Почтовый индекс | R |
| `house` | varchar |  | Дом | R |
| `district` | varchar |  | Район | R |
| `country` | varchar |  | Страна | R |
| `city` | varchar |  | Город | R |
| `street` | varchar |  | Улица | R |
| `region` | varchar |  | Область | R |
| `type_id` | reference | [`adr_type`](#adr_type) | Тип | R |
| `locality` | varchar |  | Населенный пункт | R |
| `field12` | varchar |  | Поле 12 | R |

<a id="companies_bank"></a>
#### `companies_bank` — Банковские счета

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_id` | reference | [`companies`](#companies) | Организации |  |
| `bank_id` | reference | `its_bank` | Банк | R |
| `iban` | varchar |  | Номер счета | RU |
| `currency_id` | reference | `its_currency` | Валюта |  |
| `its_bcc_openapi_id` | reference | `its_bcc_openapi` | BCC OpenAPI |  |
| `balance` | double |  | Баланс |  |

**Табличные части:** `companies_bank_currency` → `companies_bank_currency`.`companies_bank_id` (Взаиморасчеты в валютах)

**На неё ссылаются:** `companies.hr_payroll_companies_bank_id`, `companies_bank_currency.companies_bank_id`

<a id="companies_bank_currency"></a>
#### `companies_bank_currency` — Взаиморасчеты в валютах

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_bank_id` | reference | [`companies_bank`](#companies_bank) | Банковские счета |  |
| `currency_id` | reference | `its_currency` | Валюта | R |

<a id="companies_branch"></a>
#### `companies_branch` — Филиалы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `company_id` | reference | [`companies`](#companies) | Филиал | R |

<a id="companies_cat"></a>
#### `companies_cat` — Категория компании

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**Табличные части:** `companies_cat_role` → `companies_cat_role`.`companies_cat_id` (Роли у первого руководителя)

**На неё ссылаются:** `companies.cat_id`, `companies_cat_role.companies_cat_id`

<a id="companies_cat_role"></a>
#### `companies_cat_role` — Роли у первого руководителя

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_cat_id` | reference | [`companies_cat`](#companies_cat) | Категория компании |  |
| `role_id` | reference | [`roles`](#roles) | Роль | R |

<a id="companies_cont"></a>
#### `companies_cont` — Контакты

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_id` | reference | [`companies`](#companies) | Организации |  |
| `type_id` | reference | [`cont_types`](#cont_types) | Тип контакта | R |
| `cont` | varchar |  | Контакт | R |

<a id="companies_founder"></a>
#### `companies_founder` — Учредители компании

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_id` | reference | [`companies`](#companies) | Организации |  |
| `name1` | varchar |  | Фамилия | R |
| `name2` | varchar |  | Имя | R |
| `name3` | varchar |  | Отчество | R |
| `iin` | varchar |  | ИИН | R |

<a id="companies_nds"></a>
#### `companies_nds` — Постановка на учет НДС

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_id` | reference | [`companies`](#companies) | Организации |  |
| `date1` | date |  | Дата с | R |
| `series` | varchar |  | Серия | R |
| `num` | varchar |  | Номер сертификата | R |
| `date2` | date |  | Дата по |  |
| `nds_rate_id` | reference | `its_nds_rate` | Ставка НДС | R |

<a id="companies_registrator"></a>
#### `companies_registrator` — Регистраторы организации

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_id` | reference | [`companies`](#companies) | Организации |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |

<a id="companies_taxbenef"></a>
#### `companies_taxbenef` — Налоговые льготы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_id` | reference | [`companies`](#companies) | Организации |  |
| `num_taxbenef` | varchar |  | Код налоговой льготы | R |
| `date1` | date |  | Дата с | R |
| `date2` | date |  | Дата по (включительно) | R |
| `no_nds` | boolean |  | Без НДС | R |
| `no_ipn` | boolean |  | Без ИПН |  |

<a id="companies_taxreg"></a>
#### `companies_taxreg` — Регистрация в налоговом органе

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_id` | reference | [`companies`](#companies) | Организации |  |
| `date1` | date |  | Дата с | R |
| `date2` | date |  | Дата по (включительно) |  |
| `taxorg_id` | reference | `its_r_taxorg` | Налоговый орган | R |
| `mode_id` | reference | `its_r_taxmode` | Режим налообложения |  |

<a id="companies_template"></a>
#### `companies_template` — Шаблоны компаний

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `companies_id` | reference | [`companies`](#companies) | Компания |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `template` | longtext |  | Шаблон |  |

<a id="companies_workspace"></a>
#### `companies_workspace` — Рабочее место

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `companies_id` | reference | [`companies`](#companies) | Организации |  |
| `address` | varchar |  | Адрес рабочего места | R |
| `pe_kato_id` | reference | `its_pe_kato` | КАТО |  |

<a id="cont_groups"></a>
#### `cont_groups` — Contact Groups

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RU |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `cont_types.group_id`

<a id="cont_types"></a>
#### `cont_types` — Contact Types

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `nn` | integer |  | Nn |  |
| `code` | varchar |  | Код | UO |
| `group_id` | reference | [`cont_groups`](#cont_groups) | Group | R |
| `icon` | varchar |  | Icon |  |
| `di_ch_type_id` | reference | [`di_ch_types`](#di_ch_types) | Канал |  |
| `do_analog_code` | varchar |  | Аналог в до |  |

**На неё ссылаются:** `companies_cont.type_id`, `user_cont.type_id`

<a id="core_comments"></a>
#### `core_comments` — Комментарии

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `req_id` | integer |  | ID заявки |  |
| `answer_to` | reference | [`core_comments`](#core_comments) | Ответ на |  |

**Табличные части:** `core_comments_users` → `core_comments_users`.`core_comments_id` (Пользователи); `core_comments_files` → `core_comments_files`.`core_comments_id` (Файлы)

**На неё ссылаются:** `core_comments.answer_to`, `core_comments_files.core_comments_id`, `core_comments_users.core_comments_id`

<a id="core_comments_files"></a>
#### `core_comments_files` — Файлы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `core_comments_id` | reference | [`core_comments`](#core_comments) | Комментарии |  |
| `file_id` | reference | [`files`](#files) | Файл | R |

<a id="core_comments_users"></a>
#### `core_comments_users` — Пользователи

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `core_comments_id` | reference | [`core_comments`](#core_comments) | Комментарии |  |
| `user_id` | reference | [`users`](#users) | Пользователь | R |

<a id="core_event_types"></a>
#### `core_event_types` — core_event_types

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

<a id="core_health"></a>
#### `core_health` — Core health

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `last_check` | timestamp |  | Last Check |  |
| `sql_errors` | integer |  | SQL Error |  |
| `tables_wo_entities` | integer |  | Таблицы без сущностей |  |

<a id="core_holiday"></a>
#### `core_holiday` — Праздничные дни

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Описание |  |
| `holiday` | boolean |  | Праздник |  |
| `workday` | boolean |  | Рабочий день |  |
| `dt` | date |  | День |  |

<a id="countries"></a>
#### `countries` — Страны

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `title_eng` | varchar |  | Наименование на англисском |  |

<a id="cron_url_vars"></a>
#### `cron_url_vars` — Переменные регулярных

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `cron_url_id` | reference | [`cron_urls`](#cron_urls) | Регулярная обработка |  |
| `value` | longtext |  | Значение |  |

<a id="cron_urls"></a>
#### `cron_urls` — Регулярные обработки

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `url` | longtext |  | Ссылка |  |
| `hh` | integer |  | Часы |  |
| `mm` | integer |  | Минуты |  |
| `process_id` | reference | [`bp_processes`](#bp_processes) | Бизнес-процесс |  |

**На неё ссылаются:** `cron_url_vars.cron_url_id`

<a id="crontab"></a>
#### `crontab` — Планировщик заданий

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `warning_text` | longtext |  | Ошибка |  |
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `script` | longtext |  | Скрипт | R |
| `is_active` | boolean |  | Активен |  |
| `set_manual` | boolean |  | Установить вручную |  |
| `interval_id` | reference | [`crontab_interval`](#crontab_interval) | Интервал |  |
| `croninterval` | varchar |  | Интервал (системный вид) | R |
| `entryid` | integer |  | EntryID |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |
| `only_host` | boolean |  | Запускать на удаленном хосте |  |
| `remote_cis_id` | reference | [`remote_cis`](#remote_cis) | Удаленный хост CI-CD |  |

<a id="crontab_interval"></a>
#### `crontab_interval` — Интервал

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `crontab.interval_id`

<a id="curs"></a>
#### `curs` — Currencies

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `symbol` | varchar |  | Символ |  |

<a id="cus_pages"></a>
#### `cus_pages` — Кастомные страницы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `page_id` | reference | [`pages`](#pages) | Страница |  |
| `subquery` | text |  | Подзапрос |  |
| `template` | longtext |  | Шаблон |  |

<a id="custom_params"></a>
#### `custom_params` — Custom Params

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `param_id` | reference | [`params`](#params) | Параметр |  |
| `custom_id` | reference | [`customs`](#customs) | Клиент |  |
| `value` | varchar |  | Значение |  |

<a id="customs"></a>
#### `customs` — Customs

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | U |
| `title` | varchar |  | Наименование |  |
| `default_logo_id` | reference | [`files`](#files) | Логотип |  |

**На неё ссылаются:** `custom_params.custom_id`, `rest_services.custom_id`, `roles.custom_id`

<a id="dashboard_rows"></a>
#### `dashboard_rows` — Строки дэшбордов

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `dashboard_id` | reference | [`dashboards`](#dashboards) | Рабочий стол |  |
| `nn` | integer |  | NN |  |
| `widget_id` | reference | [`widgets`](#widgets) | Виджет |  |

<a id="dashboards"></a>
#### `dashboards` — Дэшборды

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |

**Табличные части:** `dashboard_rows` → `dashboard_rows`.`dashboard_id` (Виджеты); `dashboards_page` → `dashboards_page`.`dashboards_id` (Страницы); `dashboards_ava_page` → `dashboards_ava_page`.`dashboards_id` (Доступные для выбора страницы)

**На неё ссылаются:** `dashboard_rows.dashboard_id`, `dashboards_ava_page.dashboards_id`, `dashboards_page.dashboards_id`, `roles.default_dashboard_id`

<a id="dashboards_ava_page"></a>
#### `dashboards_ava_page` — Доступные для выбора страницы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `dashboards_id` | reference | [`dashboards`](#dashboards) | Дэшборды |  |
| `page_id` | reference | [`pages`](#pages) | Страница | R |
| `nn` | integer |  | Порядок отображения | R |
| `ui_width_id` | reference | [`ui_widths`](#ui_widths) | Ширина |  |

**Табличные части:** `dashboards_ava_page_user` → `dashboards_ava_page_user`.`dashboards_ava_page_id` (Выбранные пользователями Доступные для выбора страницы); `dashboards_ava_page_role` → `dashboards_ava_page_role`.`dashboards_ava_page_id` (Доступные страницы для ролей)

**На неё ссылаются:** `dashboards_ava_page_role.dashboards_ava_page_id`, `dashboards_ava_page_user.dashboards_ava_page_id`

<a id="dashboards_ava_page_role"></a>
#### `dashboards_ava_page_role` — Доступные страницы для ролей

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `dashboards_ava_page_id` | reference | [`dashboards_ava_page`](#dashboards_ava_page) | Доступные для выбора страницы |  |
| `role_id` | reference | [`roles`](#roles) | Роль | R |

<a id="dashboards_ava_page_user"></a>
#### `dashboards_ava_page_user` — Выбранные пользователями Доступные для выбора страницы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `dashboards_ava_page_id` | reference | [`dashboards_ava_page`](#dashboards_ava_page) | Доступные для выбора страницы |  |
| `user_id` | reference | [`users`](#users) | Пользователь | R |

<a id="dashboards_page"></a>
#### `dashboards_page` — Страницы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `dashboards_id` | reference | [`dashboards`](#dashboards) | Дэшборды | O |
| `page_id` | reference | [`pages`](#pages) | Страница | RO |
| `nn` | integer |  | Порядок | R |
| `ui_width_id` | reference | [`ui_widths`](#ui_widths) | Ширина | R |

**Табличные части:** `dashboards_page_role` → `dashboards_page_role`.`dashboards_page_id` (Роли); `dashboards_page_exrole` → `dashboards_page_exrole`.`dashboards_page_id` (Не показывать следующим ролям)

**На неё ссылаются:** `dashboards_page_exrole.dashboards_page_id`, `dashboards_page_role.dashboards_page_id`

<a id="dashboards_page_exrole"></a>
#### `dashboards_page_exrole` — Не показывать следующим ролям

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `dashboards_page_id` | reference | [`dashboards_page`](#dashboards_page) | Страницы |  |
| `role_id` | reference | [`roles`](#roles) | Роль | R |

<a id="dashboards_page_role"></a>
#### `dashboards_page_role` — Роли

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `dashboards_page_id` | reference | [`dashboards_page`](#dashboards_page) | Страницы | O |
| `role_id` | reference | [`roles`](#roles) | Роль | RO |

<a id="data_types"></a>
#### `data_types` — Типы данных

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `addon` | varchar |  | Дополнительно |  |
| `db_data_type` | varchar |  | Тип данных в СУБД |  |
| `ui_default_component_id` | reference | [`ui_components`](#ui_components) | Компонент по умолчанию |  |
| `is_advanced_filter` | boolean |  | Дополнительный фильтр |  |
| `ora_db_data_type` | varchar |  | Тип данных в Oracle |  |
| `ora_addon` | varchar |  | Oracle Дополнительно |  |
| `need_length` | boolean |  | Нужна длина |  |
| `max_length` | integer |  | Максимальная длина |  |
| `pg_db_data_type` | varchar |  | Postgresql тип данных |  |
| `pg_addon` | varchar |  | Дополнительно в Postgresql |  |
| `show_in_designer` | boolean |  | Показывать в дизайнере |  |

**На неё ссылаются:** `acc_cls_attrs.data_type_id`, `apis_in.data_type_id`, `apis_out.data_type_id`, `bp_process_type_vars.data_type_id`, `bp_process_vars.data_type_id`, `brm_rule_cols.data_type_id`, `brm_rule_params.data_type_id`, `brm_rules.data_type_id`, `data_types_fmt.data_types_id`, `entity_attrs.data_type_id`, `entity_cus_attrs.data_type_id`, `entity_type_attrs.data_type_id`, `filter_funcs.data_type_id`, `filter_set_dtls.data_type_id`, `page_params.data_type_id`, `params.data_type_id`, `report_params.data_type_id`, `soap_m.data_type_id`, `struct_fields.data_type_id`, `table_part_params.data_type_id`, `ui_comp_params.data_type_id`, `ui_comp_toolbox.default_data_type_id`, `ui_component_data_types.data_type_id`

<a id="data_types_fmt"></a>
#### `data_types_fmt` — Форматирование

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `data_types_id` | reference | [`data_types`](#data_types) | Типы данных |  |
| `template_func_id` | reference | [`template_funcs`](#template_funcs) | Функция | R |
| `code` | varchar |  | Code | O |

<a id="db_schema"></a>
#### `db_schema` — db_schema

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `entities.db_schema_id`, `modules.db_schema_id`

<a id="dep_grp"></a>
#### `dep_grp` — Группы подразделений

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `deps_id` | reference | [`deps`](#deps) | Подразделения | R |
| `type_id` | reference | [`dep_grp_type`](#dep_grp_type) | Вид группы | R |

**Табличные части:** `dep_grp_user` → `dep_grp_user`.`dep_grp_id` (Сотрудники в группе подразделений)

**На неё ссылаются:** `dep_grp_user.dep_grp_id`

<a id="dep_grp_type"></a>
#### `dep_grp_type` — Виды групп подразделений

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование | R |
| `code` | varchar |  | Код | UO |

**Табличные части:** `dep_grp_type_defuser` → `dep_grp_type_defuser`.`dep_grp_type_id` (Пользователи по умолчанию)

**На неё ссылаются:** `dep_grp.type_id`, `dep_grp_type_defuser.dep_grp_type_id`, `task_approve_t_s.dep_grp_type_id`

<a id="dep_grp_type_defuser"></a>
#### `dep_grp_type_defuser` — Пользователи по умолчанию

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `dep_grp_type_id` | reference | [`dep_grp_type`](#dep_grp_type) | Виды групп подразделений |  |
| `user_id` | reference | [`users`](#users) | Пользователь | R |

<a id="dep_grp_user"></a>
#### `dep_grp_user` — Сотрудники в группе подразделений

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `dep_grp_id` | reference | [`dep_grp`](#dep_grp) | Группы подразделений |  |
| `user_id` | reference | [`users`](#users) | Сотрудник | R |

<a id="deps"></a>
#### `deps` — Отделы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `company_id` | reference | [`companies`](#companies) | Компания |  |
| `address` | varchar |  | Адрес |  |
| `manager_id` | reference | [`users`](#users) | Менеджер подразделения |  |
| `city_id` | reference | [`cities`](#cities) | Город |  |
| `short_title` | varchar |  | Краткое наименование |  |
| `parent_id` | reference | [`deps`](#deps) | Родительский отдел |  |
| `is_archive` | boolean |  | Не использовать |  |
| `title_perevod` | varchar |  | Наименование перевод |  |
| `nn_field` | integer |  | Доп. упорядочивание |  |
| `raion_koef` | integer |  | Районный коэффициент |  |
| `is_detached` | boolean |  | Обособленный |  |
| `formed` | boolean |  | Сформировано |  |
| `deformed` | boolean |  | Разформировано |  |
| `deformed_dt` | timestamp |  | Дата Разформирования |  |
| `okved` | varchar |  | Код ОКВЭД |  |
| `del_add_holiday_y` | integer |  | Удалить кол-во. доп. отпуска в год |  |
| `ext_code` | varchar |  | Внешний код |  |
| `users_companies_id` | reference | [`users_companies`](#users_companies) | Карточка руководителя |  |
| `title_kk` | varchar |  | Наименование на казахском |  |
| `title_tp` | varchar |  | Наименование в творительном падеже |  |
| `title_dp` | varchar |  | Наименование в дательном падеже |  |
| `title_rp` | varchar |  | Наименование в родительном падеже |  |
| `title_vp` | varchar |  | Винительный падеж |  |

**На неё ссылаются:** `accounts.dep_id`, `companies.main_dep_id`, `dep_grp.deps_id`, `deps.parent_id`, `deps_branch.deps_id`, `deps_head.deps_id`, `emp_gph.deps_id`, `orgdep.dep_id`, `staff_position.deps_id`, `user_dep.dep_id`, `users.dep_id`, `users_companies.deps_id`, `users_group.owner_dep_id`

<a id="deps_branch"></a>
#### `deps_branch` — Филиалы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `deps_id` | reference | [`deps`](#deps) | Подразделения |  |
| `cli_id` | reference | `its_cli` | Филиал | R |

<a id="deps_head"></a>
#### `deps_head` — Руководители подразделения

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `deps_id` | reference | [`deps`](#deps) | Подразделения |  |
| `user_id` | reference | [`users`](#users) | Сотрудник | R |

<a id="detail_queries"></a>
#### `detail_queries` — Запросы детализации

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `warning_text` | longtext |  | Текст предупреждения |  |
| `detail_id` | reference | [`details`](#details) | Деталь | O |
| `code` | varchar |  | Код | RO |
| `title` | varchar |  | Наименование |  |
| `sql_text` | text |  | SQL запрос |  |
| `is_auto` | boolean |  | Автогенерация |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `is_valid` | boolean |  | Валидирован |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |

**Табличные части:** `detail_query_field` → `detail_query_field`.`detail_query_id` (Поля)

**На неё ссылаются:** `detail_query_field.detail_query_id`, `page_card_ds.detail_query_id`

<a id="detail_query_field"></a>
#### `detail_query_field` — Поля запросов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `detail_query_id` | reference | [`detail_queries`](#detail_queries) | Запрос детали |  |

**На неё ссылаются:** `page_card_ds_field.detail_query_field_id`

<a id="details"></a>
#### `details` — Детализации

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_id` | reference | [`entities`](#entities) | Entity | RO |
| `is_public` | boolean |  | Публичный доступ |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `is_auto` | boolean |  | Автогенерация |  |

**Табличные части:** `detail_queries` → `detail_queries`.`detail_id` (Запросы детали)

**На неё ссылаются:** `bp_at_langs.detail_id`, `bp_process_email_tpls.detail_id`, `bp_ut_tpls.detail_id`, `detail_queries.detail_id`, `doc_templates.detail_id`, `entities.detail_id`, `exp_templates.detail_id`, `pages.detail_id`

<a id="di_ch_procs"></a>
#### `di_ch_procs` — Процедуры в канале

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `ch_id` | reference | [`di_chs`](#di_chs) | Канал |  |
| `proc_id` | reference | [`di_procs`](#di_procs) | Процедура |  |
| `is_active` | boolean |  | Активная |  |

<a id="di_ch_types"></a>
#### `di_ch_types` — Типы каналов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `send_script` | longtext |  | Скрипт отправки |  |
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `is_omni` | boolean |  | Омниканальный |  |
| `icon` | varchar |  | Иконка |  |

**На неё ссылаются:** `cont_types.di_ch_type_id`, `di_chs.ch_type_id`, `di_providers.ch_type_id`

<a id="di_chs"></a>
#### `di_chs` — Каналы рассылок

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `ch_type_id` | reference | [`di_ch_types`](#di_ch_types) | Тип канала рассылки |  |
| `title` | varchar |  | Наименование |  |
| `smtp_host` | varchar |  |  |  |
| `smtp_port` | integer |  |  |  |
| `smtp_user` | varchar |  |  |  |
| `smtp_password` | varchar |  |  |  |
| `sms_url_tpl` | varchar |  |  |  |
| `code` | varchar |  | Код | UO |
| `smtp_from` | varchar |  | Smtp From |  |
| `smtp_from_text` | varchar |  |  |  |
| `sms_user` | varchar |  | SMS User |  |
| `sms_password` | varchar |  | SMS Password |  |
| `voice_phone_from` | varchar |  | Voice Phone From |  |
| `smtp_is_tls` | boolean |  | SMTP Is TLS |  |
| `allow_col_send` | boolean |  | Разрешить отправку в Collection |  |
| `whatsapp_token` | varchar |  | Whatsapp Token |  |
| `whatsapp_profile_path` | varchar |  | Whatsapp Profile path |  |
| `whatsapp_api_url` | varchar |  | Whatsapp API URL |  |
| `whatsapp_api_report_url` | varchar |  |  |  |
| `token` | varchar |  | Token |  |
| `pwd` | varchar |  | Пароль |  |
| `instance_id` | varchar |  | Инстанция |  |
| `is_private` | boolean |  | Личный канал |  |
| `imap_host` | varchar |  | IMAP Host |  |
| `imap_port` | integer |  | IMAP port |  |
| `smtp_html` | boolean |  | As Html |  |
| `imap_last_uid` | integer |  | Последний UID |  |
| `manager_id` | reference | [`users`](#users) | Менеджер |  |
| `provider_id` | reference | [`di_providers`](#di_providers) | Провайдер |  |
| `vk_group_id` | varchar |  | Group ID |  |
| `vk_confirm_code` | varchar |  | Confirm Code |  |
| `secret` | varchar |  | Секретный ключ |  |

**Табличные части:** `di_ch_procs` → `di_ch_procs`.`ch_id` (Обработчики)

**На неё ссылаются:** `di_ch_procs.ch_id`, `di_templates.ch_id`, `email_plan.ch_id`

<a id="di_procs"></a>
#### `di_procs` — Процедуры обработки

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `script` | longtext |  | Скрипт |  |
| `imap_script` | longtext |  | IMAP script |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `di_ch_procs.proc_id`

<a id="di_providers"></a>
#### `di_providers` — Провайдеры

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `ch_type_id` | reference | [`di_ch_types`](#di_ch_types) | Вид канала | R |
| `imap_host` | varchar |  |  |  |
| `imap_port` | integer |  |  |  |
| `smtp_host` | varchar |  |  |  |
| `smtp_port` | integer |  |  |  |

**На неё ссылаются:** `di_chs.provider_id`

<a id="di_sms_log"></a>
#### `di_sms_log` — SMS logs

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `response` | longtext |  |  |  |
| `phone` | varchar |  |  |  |
| `sms` | longtext |  | phone |  |
| `channel` | integer |  |  |  |

<a id="di_template_files"></a>
#### `di_template_files` — Di Template Files

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `template_id` | reference | [`di_templates`](#di_templates) | Template |  |
| `file_id` | reference | [`files`](#files) | File Id | R |

<a id="di_templates"></a>
#### `di_templates` — di_templates

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `test_account_id` | reference | [`accounts`](#accounts) | Test Account |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `template` | longtext |  | Template |  |
| `ch_id` | reference | [`di_chs`](#di_chs) | Channel | R |
| `subject` | varchar |  | Subject |  |
| `au_max_retries` | integer |  | MaxRetries |  |
| `au_retry_time` | integer |  | RetryTime |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |

**На неё ссылаются:** `di_template_files.template_id`

<a id="dirs"></a>
#### `dirs` — Директории

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `filename_as_uuid` | boolean |  | Файл как UUID |  |
| `access_control` | boolean |  | Проверка доступа |  |
| `allowed_ftg_id` | reference | [`file_type_groups`](#file_type_groups) | Допустимая группа типов файлов |  |
| `path_expr` | varchar |  | Выражение для добавления пути |  |
| `on_upload_script` | longtext |  | Скрипт при загрузке |  |
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `unix_path` | varchar |  | Unix путь | R |
| `win_path` | varchar |  | Windows путь |  |
| `is_image_dir` | boolean |  | Папка с картинками? |  |
| `restservice_id` | reference | [`rest_services`](#rest_services) | Rest Service ID |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |
| `max_size_byte` | integer |  | Максимальный размер в байтах |  |
| `is_s3bucket` | boolean |  | Используется S3 Bucket |  |
| `s3bucket_id` | reference | [`s3bucket`](#s3bucket) | S3 Bucket |  |
| `davput` | boolean |  | Возможность записывать через DAV |  |
| `on_read_script` | longtext |  | Скрипт при чтении |  |

**На неё ссылаются:** `files.dir_id`

<a id="division"></a>
#### `division` — Дивизион

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

<a id="doc_numerators"></a>
#### `doc_numerators` — Нумератор документов по складу

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `prefix` | varchar |  | Префикс |  |
| `value` | integer |  | Значение |  |
| `zeros` | integer |  | Нули слева |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `value2` | integer |  | Значение2 |  |
| `value3` | integer |  | Значение3 |  |
| `value4` | integer |  | Значение4 |  |
| `value5` | integer |  | Значение5 |  |

<a id="doc_templates"></a>
#### `doc_templates` — Шаблоны документов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `template` | longtext |  | Шаблон |  |
| `detail_id` | reference | [`details`](#details) | Деталь |  |

<a id="domain_param_values"></a>
#### `domain_param_values` — Параметры доменов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `domain_id` | reference | [`domains`](#domains) | Домен |  |
| `param_id` | reference | [`params`](#params) | Параметр |  |
| `value` | varchar |  | Значение |  |

<a id="domains"></a>
#### `domains` — Домены

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `domain` | varchar |  | Домен |  |

**Табличные части:** `domain_param_values` → `domain_param_values`.`domain_id` (Параметры домена)

**На неё ссылаются:** `domain_param_values.domain_id`

<a id="eds_r_profile_type"></a>
#### `eds_r_profile_type` — Вид ЭЦП

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

<a id="eds_row"></a>
#### `eds_row` — ЭЦП по документу

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `iin` | varchar |  | ИИН |  |
| `bin` | varchar |  | БИН |  |
| `fio` | varchar |  | ФИО |  |
| `orgname` | varchar |  | Наименование организации |  |
| `issuer` | varchar |  | Кем Выдано |  |
| `sign_at` | current_datetime |  | Дата подписания |  |
| `cms` | longtext |  | Подпись |  |
| `not_before` | timestamp |  | ЭЦП действует с |  |
| `not_after` | timestamp |  | ЭЦП действует по |  |
| `alg` | varchar |  | Алгоритм |  |
| `email` | varchar |  | E-mail |  |
| `serialnum` | varchar |  | Serial Number |  |
| `entity_pk` | varchar |  | Entity PK |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `key_usage` | varchar |  |  |  |
| `task_id` | reference | [`tasks`](#tasks) |  |  |
| `text_to_sign` | longtext |  | Текст для подписания |  |
| `extended_key_usage` | varchar |  |  |  |

<a id="email_inbox_logs"></a>
#### `email_inbox_logs` — Email Inbox Log

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `body` | longtext |  | Сообщение |  |
| `code` | varchar |  | Код |  |
| `email` | varchar |  | E-mail |  |
| `email_from` | varchar |  |  |  |
| `last_error` | longtext |  | Текст ошибки |  |
| `posted` | boolean |  | Проведен |  |
| `subject` | longtext |  | Тема |  |
| `title` | varchar |  | Наименование |  |
| `processed` | boolean |  | Обработано |  |
| `processed_log` | longtext |  |  |  |

<a id="email_logs"></a>
#### `email_logs` — Email Log

*модуль `core`; тип `document`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `email` | varchar |  | E-mail |  |
| `email_from` | varchar |  |  |  |
| `posted` | boolean |  | Проведен |  |
| `move_id` | reference | [`acc_moves`](#acc_moves) | Движение |  |
| `subject` | longtext |  | Тема |  |
| `body` | longtext |  | Сообщение |  |
| `last_error` | longtext |  | Текст ошибки |  |

<a id="email_plan"></a>
#### `email_plan` — Запланированные E-mail сообщения

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `email` | varchar |  | E-mail |  |
| `subject` | longtext |  | Тема сообщения |  |
| `body` | longtext |  | Текст сообщения |  |
| `plan_dt` | timestamp |  | Дата плановой отправки |  |
| `sent` | timestamp |  | Дата фактической отправки |  |
| `ch_id` | reference | [`di_chs`](#di_chs) | Канал |  |

<a id="emp_gph"></a>
#### `emp_gph` — Сотрудники ГПХ

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `users_id` | reference | [`users`](#users) | Пользователи |  |
| `deps_id` | reference | [`deps`](#deps) | Подразделение |  |
| `project_id` | reference | [`projects`](#projects) | Проект |  |
| `company_id` | reference | [`companies`](#companies) | Организация |  |
| `is_delete` | boolean |  | Пометка на удаление |  |
| `is_arch` | boolean |  | В архив |  |

<a id="emp_type"></a>
#### `emp_type` — Вид занятости

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

<a id="entities"></a>
#### `entities` — Сущность

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `module_id` | reference | [`modules`](#modules) | Модуль | R |
| `is_full_audit` | boolean |  | Полный аудит |  |
| `parent_entity_id` | reference | [`entities`](#entities) | Родительская сущность |  |
| `parent_entity_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Родительский атрибут |  |
| `entity_type_id` | reference | [`entity_types`](#entity_types) | Entity Type | R |
| `def_sel_query_id` | reference | [`queries`](#queries) | Запрос по умолчанию |  |
| `to_cloud` | boolean |  | В облако |  |
| `rewrite_cloud` | boolean |  | Заменять в облаке |  |
| `lookup_expr` | longtext |  | Выражение для выборки |  |
| `lookup_page_id` | reference | [`pages`](#pages) | Страница для обзора |  |
| `list_page_id` | reference | [`pages`](#pages) | Списочная страница |  |
| `detail_id` | reference | [`details`](#details) | Деталь |  |
| `detail_page_id` | reference | [`pages`](#pages) | Детализация |  |
| `row_color_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут цвета строки |  |
| `nogit` | boolean |  | Не выгружать в GIT |  |
| `help_html` | longtext |  | Справочная информация |  |
| `readonly_detail_sql` | text |  | Только-чтение SQL для детали |  |
| `is_user_data` | boolean |  | Польз. данные? |  |
| `module_code` | varchar |  | Код модуля | F |
| `task_approve_t_id` | reference | [`task_approve_t`](#task_approve_t) | Шаблон согласования |  |
| `docnum_after_approve` | boolean |  | Нумеровать после согласования |  |
| `gen_by_page_ui_block` | boolean |  | Генерировать по Блокам страниц |  |
| `use_trash` | boolean |  | Использовать корзину при удалении |  |
| `title_kk` | varchar |  | Наименование на казахском |  |
| `title_ru` | varchar |  | Наименование на русском |  |
| `trigger_log` | boolean |  | Триггер-Аудит |  |
| `db_schema_id` | reference | [`db_schema`](#db_schema) | Schema |  |
| `sla_enable` | boolean |  | SLA включен |  |

**Табличные части:** `entity_attrs` → `entity_attrs`.`entity_id` (Атрибуты); `pages` → `pages`.`entity_id` (Страницы); `entity_ui_blocks` → `entity_ui_blocks`.`entity_id` (UI - Блоки (устарело)); `table_parts` → `table_parts`.`entity_id` (Табличные части); `entity_validators` → `entity_validators`.`entity_id` (Валидаторы); `error_check` → `error_check`.`entity_id` (Проверка на ошибки); `queries` → `queries`.`entity_id` (Запросы); `entity_bp_processes` → `bp_processes`.`action_entity_id` (Бизнес-процессы); `details` → `details`.`entity_id` (Детализации); `entity_view_limits` → `entity_view_limits`.`entity_id` (Ограничения видимости); `entities$grants` → `entity_grants`.`entity_id` (Полномочия); `filter_sets` → `filter_sets`.`entity_id` (Фильтры); `entity_idx` → `entity_idx`.`entities_id` (Индексы); `entity_fk` → `entity_fk`.`entities_id` (Foreign Keys)

**На неё ссылаются:** `acc_cls_attrs.entity_link_id`, `acc_datas.entity_id`, `acc_moves.entity_id`, `acc_opers.entity_id`, `bp_process_type_vars.entity_link_id`, `bp_process_vars.entity_link_id`, `bp_processes.action_entity_id`, `bp_rule.entity_id`, `brm_rule_cols.data_type_entity_id`, `brm_rule_params.entity_link_id`, `changed_rows.entity_id`, `companies_template.entity_id`, `core_comments.entity_id`, `detail_queries.entity_id`, `details.entity_id`, `di_templates.entity_id`, `doc_numerators.entity_id`, `eds_row.entity_id`, `entities.parent_entity_id`, `entity_acts.entity_id`, `entity_attrs.entity_id`, `entity_attrs.entity_link_id`, `entity_cus_attrs.entity_id`, `entity_cus_attrs.entity_link_id`, `entity_fk.entities_id`, `entity_fk.references_entity_id`, `entity_grants.entity_id`, `entity_idx.entities_id`, `entity_module_sql.entity_id`, `entity_type_attrs.entity_link_id`, `entity_ui_blocks.entity_id`, `entity_validators.entity_id`, `entity_view_limits.entity_id`, `error_check.entity_id`, `error_rows.entity_code`, `events.entity_id`, `exp_templates.entity_id`, `exp_tmp_acs.entity_type_id`, `filter_save_users.entity_id`, `filter_set_dtls.entity_link_id`, `filter_sets.entity_id`, `global_msg.entity_id`, `imp_fields.entity_id`, `locked_rows.entity_id`, `notifications.badge_to_entity_id`, `pages.entity_id`, `pages_ui_blocks_n.entity_id`, `params.entity_link_id`, `patch_in_obj.entity_id`, `patch_out_obj.entity_id`, `queries.entity_id`, `report_entities.entity_id`, `reports.entity_id`, `sla.entity_id`, `sla_cnd_pause.entity_id`, `sla_cnd_reset.entity_id`, `sla_cnd_start.entity_id`, `sla_cnd_stop.entity_id`, `sla_pk.entity_id`, `struct_fields.enitity_link_id`, `table_part_cols.entity_id`, `table_part_cols.entity_link_id`, `table_parts.entity_id`, `table_parts.entity_link_id`, `task_hst.entity_id`, `task_staff.entity_id`, `task_statuses.entity_id`, `tasks.entity_id`, `trash.entity_id`, `ui_comp_toolbox.entity_link_id`, `value_backups.entity_id`

<a id="entity_acts"></a>
#### `entity_acts` — Entity Actions

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | U |
| `title` | varchar |  | Наименование |  |
| `entity_id` | reference | [`entities`](#entities) | Entity |  |
| `icon` | varchar |  | Icon |  |

<a id="entity_attr_roles"></a>
#### `entity_attr_roles` — Роли для атрибутов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `can_update` | boolean |  | Можно обновить |  |
| `can_insert` | boolean |  | Можно вставить |  |

<a id="entity_attr_uicmps"></a>
#### `entity_attr_uicmps` — Параметры компонента атрибута

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут | RO |
| `ui_comp_param_id` | reference | [`ui_comp_params`](#ui_comp_params) | Параметр | RO |
| `value` | varchar |  | Значение |  |

<a id="entity_attr_update_rules"></a>
#### `entity_attr_update_rules` — Правила обновления атрибутов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `ruletext` | varchar |  | Правило |  |
| `ora_ruletext` | varchar |  | Oracle Rule текст |  |
| `update_rule` | varchar |  |  |  |
| `delete_rule` | varchar |  |  |  |

**На неё ссылаются:** `bp_process_vars.rule_id`, `entity_attrs.rule_id`, `entity_cus_attrs.rule_id`, `entity_fk.update_rule_id`, `entity_type_attrs.rule_id`

<a id="entity_attrs"></a>
#### `entity_attrs` — Атрибуты сущностей

*модуль `core`; тип `reference`; родитель `entities` по `entity_id`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `ui_ng_disabled` | longtext |  | UI Ng Disabled |  |
| `ui_angular_default_value` | longtext |  | Значение по умолчанию для Angular 2+ |  |
| `list_id` | reference | [`lists`](#lists) | List |  |
| `rule_id` | reference | [`entity_attr_update_rules`](#entity_attr_update_rules) | Правило обновления |  |
| `code` | varchar |  | Код | O |
| `title` | varchar | [`entity_attrs`](#entity_attrs) (логич.) | Наименование |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных | R |
| `is_formula` | boolean |  | Формула? |  |
| `formula` | text |  | Формула |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность | RO |
| `len` | integer |  | Длина |  |
| `entity_link_id` | reference | [`entities`](#entities) | Связанная сущность |  |
| `uq` | boolean |  | Уникальный |  |
| `short_title` | varchar |  | Краткое название |  |
| `rq` | boolean |  | Обязательно на сервере |  |
| `is_default_current_user` | boolean | [`entity_attrs`](#entity_attrs) (логич.) | Текущий пользователь по умолчанию? |  |
| `default_user_var_id` | reference | [`user_vars`](#user_vars) | Значение переменной пользователя |  |
| `on_update_user_var_id` | reference | [`user_vars`](#user_vars) | При обновлении текущий пользователь |  |
| `show_col` | boolean |  | Показывать столбец |  |
| `hide_field` | boolean |  | Скрывать поле |  |
| `nn_field` | integer |  | Порядок поля |  |
| `ui_component_id` | reference | [`ui_components`](#ui_components) | UI Компонент |  |
| `ui_ng_if` | text |  | AngularJs IF |  |
| `ui_width_id` | reference | [`ui_widths`](#ui_widths) | Ширина |  |
| `ui_block_id` | reference | [`entity_ui_blocks`](#entity_ui_blocks) | UI Блок |  |
| `restrict_edit` | boolean |  | Запрет коррекции поля |  |
| `allow_edit2roles` | boolean |  | Разрешить редактировать только указанным ролям |  |
| `restrict_edit_error` | boolean |  | Показывать ошибку при запрете коррекции |  |
| `icon` | varchar |  | Icon |  |
| `help_html` | longtext |  | Справочная информация |  |
| `data_hide_list` | boolean |  | Прятать данные с списке |  |
| `ui_dubl` | boolean |  | Разрешить дублировать |  |
| `is_object` | boolean |  | Is Object |  |
| `inner_join` | boolean |  | Inner Join |  |
| `ui_ng_default_value` | text |  | Значение по умолчанию (angularjs) |  |
| `ui_tp_ng_if` | longtext |  | AngularJs IF для Табличной части |  |
| `sql_field_link` | boolean |  | Добавлять поле в связанной сущности |  |
| `ui_ng_save_if` | longtext |  | Сохранять только при условии |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |
| `ui_linked_attr` | text |  | Связанное значение атрибута |  |
| `ui_rq` | boolean |  | Обязательно на клиенте |  |
| `col_nn` | integer |  | Порядок в колонках |  |
| `add_to_notify` | boolean |  | Добавлять к тексту уведомления |  |
| `file_type_id` | reference | [`file_types`](#file_types) | Тип файла для выгрузки файла |  |
| `rq_send` | boolean |  | Обязательно при подаче |  |
| `encrypt` | boolean |  | Шифровать данные |  |
| `linked_counting` | boolean |  | Учитывать связанную таблицу в подсчете количества |  |
| `data_hide_detail` | boolean |  | Прятать данные в детализации |  |
| `ui_rq_fake` | boolean |  | Показывать обязательность (fake) |  |

**Табличные части:** `entity_attr_uicmps` → `entity_attr_uicmps`.`attr_id` (Компоненты атрибутов); `entity_attrs_ui_event` → `entity_attrs_ui_event`.`entity_attrs_id` (События атрибутов)

**На неё ссылаются:** `bp_processes.wf_status_attr_id`, `bp_rule_ca.cond_field1`, `brm_rule_cols.attr_id`, `entities.parent_entity_attr_id`, `entities.row_color_attr_id`, `entity_attr_roles.attr_id`, `entity_attr_uicmps.attr_id`, `entity_attrs.is_default_current_user`, `entity_attrs.title`, `entity_attrs_ui_event.entity_attrs_id`, `entity_cus_attrs.is_default_current_user`, `entity_fk_attr.attr_id`, `entity_fk_attr.references_attr_id`, `entity_grants_edit_attr.attr_id`, `entity_idx_attr.attr_id`, `entity_ui_blocks_n.attr_id`, `error_check_attr.attr_id`, `event_act_bp_ivars.entity_attr_id`, `filter_set_dtls.entity_attr_id`, `filter_sets.default_order_attr_id`, `imp_fields.attr_id`, `lowcode_n_attr.attr_id`, `pages_ui_blocks_n.attr_id`, `report_attrs.attr_id`, `report_group_attrs.attr_id`, `report_summ_attrs.attr_id`, `sla_cnd_pause.entity_attr_id`, `sla_cnd_reset.entity_attr_id`, `sla_cnd_start.entity_attr_id`, `sla_cnd_stop.entity_attr_id`, `table_part_cols.attr_id`, `table_part_cols_a.attr_id`, `table_parts.link_attr_id`, `user_vars.field_id`, `user_vars.user_entity_attr_id`

<a id="entity_attrs_ui_event"></a>
#### `entity_attrs_ui_event` — События атрибутов

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_attrs_id` | reference | [`entity_attrs`](#entity_attrs) | Entity Attributes | RO |
| `js` | longtext |  | Скрипт JS | R |
| `ui_attr_event_id` | reference | [`ui_attr_event`](#ui_attr_event) | Событие | RO |

<a id="entity_cus_attrs"></a>
#### `entity_cus_attrs` — Поля, определенные пользователем

*модуль `core`; тип `reference`; родитель `entities`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `entity_id` | reference | [`entities`](#entities) | Entity | R |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных | R |
| `list_id` | reference | [`lists`](#lists) | List |  |
| `rule_id` | reference | [`entity_attr_update_rules`](#entity_attr_update_rules) | Правило обновления |  |
| `len` | integer |  | Длина |  |
| `entity_link_id` | reference | [`entities`](#entities) | Entity Link |  |
| `uq` | boolean |  | Уникальный |  |
| `short_title` | varchar |  | Краткое название |  |
| `rq` | boolean |  | Обязательно |  |
| `is_default_current_user` | boolean | [`entity_attrs`](#entity_attrs) (логич.) | Значение тек. пользователь по умолчанию |  |
| `default_user_var_id` | reference | [`user_vars`](#user_vars) | Значение пользователь по умолчанию |  |
| `on_update_user_var_id` | reference | [`user_vars`](#user_vars) | При обновлении тек. пользователь |  |
| `icon` | varchar |  | Icon |  |
| `is_active` | boolean |  | Активен |  |
| `group_label` | varchar |  | Групповая метка |  |
| `ng_if` | varchar |  | AngularJs IF |  |
| `nn` | integer |  | Порядок |  |
| `is_formula` | boolean |  | Формула? |  |
| `formula` | varchar |  | Формула |  |
| `show_col` | boolean |  | Показывать столбец |  |

<a id="entity_event_types"></a>
#### `entity_event_types` — Entity Event Types

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `bp_processes.entity_event_type_id`

<a id="entity_fk"></a>
#### `entity_fk` — Foreign Keys

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entities_id` | reference | [`entities`](#entities) | Сущность | R |
| `code` | varchar |  | Код foreign key | RUO |
| `references_entity_id` | reference | [`entities`](#entities) | Ссылается на сущность | R |
| `update_rule_id` | reference | [`entity_attr_update_rules`](#entity_attr_update_rules) | Правила обновления | R |

**Табличные части:** `entity_fk_attr` → `entity_fk_attr`.`entity_fk_id` (Foreign Keys Attrs)

**На неё ссылаются:** `entity_fk_attr.entity_fk_id`

<a id="entity_fk_attr"></a>
#### `entity_fk_attr` — Foreign Keys Attrs

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_fk_id` | reference | [`entity_fk`](#entity_fk) | Foreign Keys |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут | R |
| `code` | varchar |  | Код | RO |
| `references_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Ссылается на атрибут | R |

<a id="entity_grants"></a>
#### `entity_grants` — Полномочия к сущностям

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `entity_id` | reference | [`entities`](#entities) | Entity | R |
| `role_id` | reference | [`roles`](#roles) | Role | R |
| `is_insert` | boolean |  | Добавить |  |
| `is_update` | boolean |  | Обновление |  |
| `is_delete` | boolean |  | Удалить |  |
| `is_list_view` | boolean |  | Просмотр списка |  |
| `is_detail_view` | boolean |  | Просмотр детализации |  |
| `view_limit_id` | reference | [`entity_view_limits`](#entity_view_limits) | Ограничение видимости | R |
| `edit_only_attr` | boolean |  | Редактировать только следующие атрибуты |  |

**Табличные части:** `entity_grants_edit_attr` → `entity_grants_edit_attr`.`entity_grants_id` (Атрибуты для редактирования)

**На неё ссылаются:** `entity_grants_edit_attr.entity_grants_id`

<a id="entity_grants_edit_attr"></a>
#### `entity_grants_edit_attr` — Атрибуты для редактирования

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_grants_id` | reference | [`entity_grants`](#entity_grants) | Полномочия к сущностям |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут | R |

<a id="entity_idx"></a>
#### `entity_idx` — Индексы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entities_id` | reference | [`entities`](#entities) | Сущность |  |
| `code` | varchar |  | Код индекса | UO |
| `title` | varchar |  | Описание индекса |  |
| `uq` | boolean |  | Уникальный |  |

**Табличные части:** `entity_idx_attr` → `entity_idx_attr`.`entity_idx_id` (Атрибуты индекса)

**На неё ссылаются:** `entity_idx_attr.entity_idx_id`

<a id="entity_idx_attr"></a>
#### `entity_idx_attr` — Атрибуты индекса

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_idx_id` | reference | [`entity_idx`](#entity_idx) | Индексы | O |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут | O |
| `code` | varchar |  |  | UO |

<a id="entity_idx_type"></a>
#### `entity_idx_type` — Тип индекса

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `tpl` | longtext |  | Шаблон |  |

<a id="entity_module_sql"></a>
#### `entity_module_sql` — SQL-Ограничение сущности по модулю

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_id` | reference | [`entities`](#entities) | Сущность | RU |
| `sql_text` | longtext |  | SQL | R |

<a id="entity_type_attrs"></a>
#### `entity_type_attrs` — entity_type_attrs

*модуль `core`; тип `reference`; родитель `entity_types`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_type_id` | reference | [`entity_types`](#entity_types) | Entity Type |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `list_id` | reference | [`lists`](#lists) | List |  |
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `len` | integer |  | Длина |  |
| `entity_link_id` | reference | [`entities`](#entities) | Entity Link |  |
| `uq` | boolean |  | Уникальный |  |
| `short_title` | varchar |  | Краткое название |  |
| `rq` | boolean |  | Обязательно |  |
| `is_default_current_user` | boolean |  | По умолчанию тек. пользователь |  |
| `rule_id` | reference | [`entity_attr_update_rules`](#entity_attr_update_rules) | Правило |  |
| `show_col` | boolean |  | Показывать столбец |  |
| `restrict_edit` | boolean |  | Запрет коррекции |  |
| `is_object` | boolean |  | Объект |  |
| `hide_field` | boolean |  | Скрывать поле |  |
| `nn` | integer |  | Порядок |  |
| `is_formula` | boolean |  | Является формулой |  |
| `formula` | longtext |  | Формула |  |
| `ui_ng_default_value` | longtext |  | Значение по умолчанию (angularjs) |  |
| `col_nn` | integer |  | Порядок в колонках |  |
| `data_hide_list` | boolean |  | Прятать в списке |  |

<a id="entity_type_pc_block"></a>
#### `entity_type_pc_block` — Кастомные вставки

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_types_id` | reference | [`entity_types`](#entity_types) | Entity Types |  |
| `place_id` | reference | [`page_cus_block_places`](#page_cus_block_places) | Место |  |
| `template` | longtext |  | Шаблон |  |
| `angular_template` | longtext |  | Angular template |  |

<a id="entity_types"></a>
#### `entity_types` — Entity Types

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `detail_page_id` | reference | [`pages`](#pages) | Страница детализации |  |
| `list_page_id` | reference | [`pages`](#pages) | Списочная страница |  |
| `gen_process_id` | reference | [`bp_processes`](#bp_processes) | Запустить процесс после публикации |  |
| `list_template` | longtext |  | Списочный шаблон |  |
| `detail_template` | longtext |  | Шаблон детализации |  |
| `list_page_tpl_id` | reference | [`page_tpls`](#page_tpls) | Шаблон списочной страницы |  |
| `detail_page_tpl_id` | reference | [`page_tpls`](#page_tpls) | Шаблон детальной страницы |  |
| `default_lookup_expr` | varchar |  | Значение выборки |  |
| `nogen_table` | boolean |  | Не генерировать таблицу |  |
| `readonly_detail_sql` | longtext |  | Только-чтение SQL для детали |  |
| `default_ui_block_tpl_id` | reference | [`ui_block_tpl`](#ui_block_tpl) | Шаблон UI Block по умолчанию |  |

**Табличные части:** `entity_type_attrs` → `entity_type_attrs`.`entity_type_id` (Атрибуты); `entity_type_pc_block` → `entity_type_pc_block`.`entity_types_id` (Кастомные вставки); `entity_types_pagegen` → `entity_types_pagegen`.`entity_types_id` (Генерировать следующие страницы)

**На неё ссылаются:** `entities.entity_type_id`, `entity_type_attrs.entity_type_id`, `entity_type_pc_block.entity_types_id`, `entity_types_pagegen.entity_types_id`

<a id="entity_types_pagegen"></a>
#### `entity_types_pagegen` — Генерировать следующие страницы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_types_id` | reference | [`entity_types`](#entity_types) | Entity Types |  |
| `suffix` | varchar |  | Суффикс кода страницы |  |
| `page_tpl_id` | reference | [`page_tpls`](#page_tpls) | Шаблон страницы | R |
| `url_add` | varchar |  | Добавить к url |  |
| `page_type_id` | reference | [`page_types`](#page_types) | Тип страницы |  |
| `code` | varchar |  | Код(для выгрузки) | O |

**Табличные части:** `entity_types_pagegen_b` → `entity_types_pagegen_b`.`entity_types_pagegen_id` (Блоки в сгенерированной странице типа сущности)

**На неё ссылаются:** `entity_types_pagegen_b.entity_types_pagegen_id`

<a id="entity_types_pagegen_b"></a>
#### `entity_types_pagegen_b` — Блоки в сгенерированной странице типа сущности

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_types_pagegen_id` | reference | [`entity_types_pagegen`](#entity_types_pagegen) | Генерировать следующие страницы |  |
| `header_title` | varchar |  | Заголовок | R |
| `ui_block_tpl_id` | reference | [`ui_block_tpl`](#ui_block_tpl) | Шаблон UI блока | R |
| `suffix` | varchar |  | Суффикс |  |
| `code` | varchar |  | Код(для выгрузки |  |

<a id="entity_ui_blocks"></a>
#### `entity_ui_blocks` — Блоки в сущности

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_id` | reference | [`entities`](#entities) | Сущность | RO |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование | R |
| `header_title` | varchar |  | Заголовок блока |  |
| `ui_width_id` | reference | [`ui_widths`](#ui_widths) | Ширина |  |
| `nn` | integer |  | Порядок |  |
| `template3` | longtext |  | Шаблон v3 |  |
| `parent_ui_block_id` | reference | [`entity_ui_blocks`](#entity_ui_blocks) | Родит. UI блок |  |
| `is_auto` | boolean |  | Автогенерация |  |
| `template` | longtext |  | Шаблон |  |
| `angular_template` | longtext |  | Angular Template |  |

**Табличные части:** `entity_ui_blocks_n` → `entity_ui_blocks_n`.`entity_ui_blocks_id` (Элементы внутри UI Блока)

**На неё ссылаются:** `entity_attrs.ui_block_id`, `entity_ui_blocks.parent_ui_block_id`, `entity_ui_blocks_n.block_id`, `entity_ui_blocks_n.entity_ui_blocks_id`, `table_parts.ui_block_id`

<a id="entity_ui_blocks_n"></a>
#### `entity_ui_blocks_n` — Элементы внутри UI Блока

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_ui_blocks_id` | reference | [`entity_ui_blocks`](#entity_ui_blocks) | Блоки в сущности | R |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `t_id` | reference | [`entity_ui_blocks_n_t`](#entity_ui_blocks_n_t) | Тип |  |
| `block_id` | reference | [`entity_ui_blocks`](#entity_ui_blocks) | Блок |  |
| `nn` | integer |  | Порядок |  |
| `tp_id` | reference | [`table_parts`](#table_parts) | Табличная часть |  |
| `angular_html` | longtext |  | Angular HTML |  |

<a id="entity_ui_blocks_n_t"></a>
#### `entity_ui_blocks_n_t` — Вид элемента

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `entity_ui_blocks_n.t_id`

<a id="entity_validator_types"></a>
#### `entity_validator_types` — Виды валидации сущности

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `entity_validators.type_id`

<a id="entity_validators"></a>
#### `entity_validators` — Валидаторы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RO |
| `title` | varchar |  | Наименование | R |
| `error_text` | varchar |  | Error Text | R |
| `entity_id` | reference | [`entities`](#entities) | Entity | R |
| `lua_script` | longtext |  | LUA скрипт |  |
| `type_id` | reference | [`entity_validator_types`](#entity_validator_types) | Тип | R |
| `sql_query` | longtext |  | SQL запрос |  |
| `recom` | text |  | Рекоммендации | R |
| `dscr` | text |  | Описание | R |
| `for_update` | boolean |  | Обновление |  |
| `for_delete` | boolean |  | Удаление |  |
| `for_insert` | boolean |  | Вставка |  |
| `for_client_init` | boolean |  | Инициализация на клиенте |  |

<a id="entity_view_limits"></a>
#### `entity_view_limits` — Ограничения видимостей

*модуль `core`; тип `reference`; родитель `entities` по `entity_id`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `warning_text` | longtext |  | Текст предупреждения |  |
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `subquery` | text |  | Подзапрос |  |
| `entity_id` | reference | [`entities`](#entities) | Entity | RO |
| `for_filter` | boolean |  | Для фильтра |  |
| `is_auto` | boolean |  | Автогенерация |  |

**На неё ссылаются:** `entity_grants.view_limit_id`

<a id="error_check"></a>
#### `error_check` — Проверка на ошибки

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `error_text` | longtext |  | Текст ошибки |  |
| `script` | longtext |  | Скрипт проверки |  |
| `code` | varchar |  | Код | O |
| `is_disabled` | boolean |  | Проверка отключена |  |

**Табличные части:** `error_check_attr` → `error_check_attr`.`error_check_id` (Атрибуты для подсветки)

**На неё ссылаются:** `error_check_attr.error_check_id`

<a id="error_check_attr"></a>
#### `error_check_attr` — Атрибуты для подсветки

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `error_check_id` | reference | [`error_check`](#error_check) | Проверка на ошибки |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут | R |

<a id="error_codes"></a>
#### `error_codes` — Коды ошибок

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `error_logs.error_code_id`

<a id="error_logs"></a>
#### `error_logs` — Логи ошибок

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `error_text` | varchar |  | Error Text |  |
| `trace` | longtext |  | Трассировка |  |
| `error_code_id` | reference | [`error_codes`](#error_codes) | Код ошибки |  |
| `details` | varchar |  | Детализация |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |

<a id="error_rows"></a>
#### `error_rows` — Ошибки в строках

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_uuid` | varchar |  | Entity UUID |  |
| `entity_code` | varchar | [`entities`](#entities) (логич.) | Entity Code |  |
| `attr_code` | varchar |  | Код атрибута |  |
| `error_text` | longtext |  | Текст ошибки |  |
| `main_uuid` | varchar |  | Main UUID |  |

<a id="event_act_bp_ivar_vtypes"></a>
#### `event_act_bp_ivar_vtypes` — Event Action_process_init_var_value_types

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `event_act_bp_ivars.value_type_id`

<a id="event_act_bp_ivars"></a>
#### `event_act_bp_ivars` — Event Action Process Init Variables

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `global_var_id` | reference | [`bp_process_vars`](#bp_process_vars) | Глобальная |  |
| `value_type_id` | reference | [`event_act_bp_ivar_vtypes`](#event_act_bp_ivar_vtypes) | Тип значения |  |
| `entity_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `text_value` | text |  | Текстовое значение |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

<a id="event_action_types"></a>
#### `event_action_types` — Event Action Types

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `event_actions.type_id`

<a id="event_actions"></a>
#### `event_actions` — event_actions

*модуль `core`; тип `table`; родитель `events` по `event_id`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `event_id` | reference |  | Event |  |
| `data` | text |  | Данные |  |
| `type_id` | reference | [`event_action_types`](#event_action_types) | Тип действия |  |
| `process_id` | reference | [`bp_processes`](#bp_processes) | Процесс |  |
| `nn` | integer |  | Порядковый номер |  |

<a id="events"></a>
#### `events` — Events

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `entity_id` | reference | [`entities`](#entities) | Entity |  |
| `on_delete` | boolean |  | При удалении |  |
| `on_update` | boolean |  | При обновлении |  |
| `on_insert` | boolean |  | On Insert |  |

<a id="exp_design"></a>
#### `exp_design` — Дизайн шаблона экспорта

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `template` | longtext |  | Шаблон дизайна |  |
| `ftype_id` | reference | [`exp_tmp_ftypes`](#exp_tmp_ftypes) | Тип файла |  |

<a id="exp_result"></a>
#### `exp_result` — Результат экспорта

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `file_id` | reference | [`files`](#files) | Файл |  |
| `md5cache` | varchar |  | MD5 Cache |  |
| `url` | longtext |  | URL |  |
| `entity_pk` | varchar |  | Entity PK |  |

<a id="exp_temp_srcs"></a>
#### `exp_temp_srcs` — Источник данных

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `exp_templates.src_id`

<a id="exp_templates"></a>
#### `exp_templates` — Export Templates

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `entity_id` | reference | [`entities`](#entities) | Сущность | R |
| `template` | longtext |  | Шаблон | R |
| `src_id` | reference | [`exp_temp_srcs`](#exp_temp_srcs) | Источник данных | R |
| `detail_id` | reference | [`details`](#details) | Деталь |  |
| `filename` | varchar |  | Имя файла | R |
| `ftype_id` | reference | [`exp_tmp_ftypes`](#exp_tmp_ftypes) | Тип файла |  |
| `autoprint` | boolean |  | Автоматическая предпросмотр без выбора |  |
| `only_users` | boolean |  | Шаблон доступен только следующим пользователям |  |
| `docx_file_id` | reference | [`files`](#files) | Docx File |  |
| `sql_condition` | longtext |  | SQL выражение для фильтрации |  |
| `is_sql_condition` | boolean |  | Фильтровать доступность шаблона через SQL |  |
| `bl_max_field` | integer |  | BL Max Field |  |
| `bl_map_b` | jsonb |  |  |  |
| `bl_map_c` | jsonb |  | bl_map_r |  |
| `bl_map_r` | jsonb |  |  |  |
| `bl_map` | jsonb |  |  |  |
| `bl_html` | longtext |  | HTML (bottom line) |  |
| `bl_fodt_with_ids` | longtext |  | FODT с ID (bottom line) |  |
| `bl_fodt_orig` | longtext |  | Оригинальный FODT (bottom line) |  |

**Табличные части:** `exp_templates_user` → `exp_templates_user`.`exp_templates_id` (Пользователи, которым доступен шаблон)

**На неё ссылаются:** `exp_templates_user.exp_templates_id`, `fodt_tpl_sessions.exp_template_id`, `fodt_tpl_versions.exp_template_id`

<a id="exp_templates_user"></a>
#### `exp_templates_user` — Пользователи, которым доступен шаблон

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `exp_templates_id` | reference | [`exp_templates`](#exp_templates) | Export Templates |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |

<a id="exp_tmp_acs"></a>
#### `exp_tmp_acs` — Автосоздание шаблонов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `ftype_id` | reference | [`exp_tmp_ftypes`](#exp_tmp_ftypes) | Тип файла |  |
| `entity_type_id` | reference | [`entities`](#entities) | Тип сущности |  |
| `template` | longtext |  | Шаблон |  |

<a id="exp_tmp_ftypes"></a>
#### `exp_tmp_ftypes` — Типы файлов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `ext` | varchar |  | Расширение файла |  |

**На неё ссылаются:** `exp_design.ftype_id`, `exp_templates.ftype_id`, `exp_tmp_acs.ftype_id`, `report_exp_tpls.exp_tmp_ftype_id`

<a id="extdbs"></a>
#### `extdbs` — Внешняя база данных

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование | R |
| `dbtype` | varchar |  | Тип базы данных | R |
| `connstr` | varchar |  | Строка соединения | R |
| `code` | varchar |  | Код | RUO |

**На неё ссылаются:** `queries.extdb_id`

<a id="file_image_sizes"></a>
#### `file_image_sizes` — Размеры файлов

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `width` | integer |  | Ширина |  |
| `height` | integer |  | Высота |  |
| `is_aspect_ratio` | boolean |  | Is Aspect Ratio |  |

<a id="file_type_group_types"></a>
#### `file_type_group_types` — Типы файлов в группе

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `file_type_id` | reference | [`file_types`](#file_types) | Тип |  |
| `group_id` | reference | [`file_type_groups`](#file_type_groups) | Группа |  |

<a id="file_type_groups"></a>
#### `file_type_groups` — Группы типов файлов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**Табличные части:** `file_type_group_types` → `file_type_group_types`.`group_id` (Доступные типы файлов)

**На неё ссылаются:** `dirs.allowed_ftg_id`, `file_type_group_types.group_id`

<a id="file_types"></a>
#### `file_types` — Типы файлов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `mime` | varchar |  | Mime |  |
| `ext` | varchar |  | Extension | U |
| `dscr` | varchar |  | Описание |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `entity_attrs.file_type_id`, `file_type_group_types.file_type_id`

<a id="files"></a>
#### `files` — Файлы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `filename` | varchar |  | Имя файла |  |
| `dir_id` | reference | [`dirs`](#dirs) | Папка |  |
| `filepath` | varchar |  | Путь к файлу |  |
| `file_url` | varchar |  | Ссылка | F |
| `s3bucket_id` | reference | [`s3bucket`](#s3bucket) | S3 Bucket |  |
| `is_s3bucket` | boolean |  | Является S3 Bucket |  |
| `preview_file_id` | reference | [`files`](#files) | Файл предпросмотра |  |
| `eds_exists` | boolean |  | Наличие ЭЦП |  |
| `idref` | varchar |  |  |  |
| `detail_md5` | varchar |  |  |  |
| `preview_last_error` | varchar |  |  |  |
| `filesize` | integer |  | Размер файла |  |

**Табличные части:** `files_eds` → `files_eds`.`files_id` (Электронные цифровые подписи); `files_otl` → `files_otl`.`files_id` (Одноразовые ссылки); `files_editing` → `files_editing`.`files_id` (Редактирование); `files_ver` → `files_ver`.`files_id` (Версии файлов)

**На неё ссылаются:** `accounts.img_file_id`, `accounts.offer_file_id`, `accounts.stamp_file_id`, `bp_processes_file_example.file_id`, `companies.header_file_id`, `companies.stamp_file_id`, `core_comments_files.file_id`, `customs.default_logo_id`, `di_template_files.file_id`, `exp_result.file_id`, `exp_templates.docx_file_id`, `files.preview_file_id`, `files_editing.files_id`, `files_eds.files_id`, `files_otl.files_id`, `files_ver.file_id`, `files_ver.files_id`, `fods_collab.files_id`, `fods_collab_ops.files_id`, `fodt_collab.files_id`, `fodt_collab_items.files_id`, `fodt_collab_ops.files_id`, `global_msg.file_id`, `modules.img_file_id`, `patch_in.file_id`, `patch_out.file_id`, `persons_cert.file_id`, `persons_edu_type.file_id`, `persons_idcard.file1_id`, `persons_idcard.file2_id`, `persons_marriage.file_id`, `task_hst.file_id`, `tasks.hand_sign_file_id`, `tasks_files.file_id`, `trello_backgrounds.file_id`, `trello_backgrounds_work.file_id`, `user_file.file_id`

<a id="files_editing"></a>
#### `files_editing` — Редактирование

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `files_id` | reference | [`files`](#files) | Файлы |  |
| `user_id` | reference | [`users`](#users) | Пользователь | R |
| `is_editing` | boolean |  | Редактирует | R |
| `config` | jsonb |  | Config | R |
| `entity_uuid` | varchar |  | entity uuid |  |
| `wait_callback` | boolean |  |  |  |
| `edit_mode` | varchar |  | Режим (collab — совместная правка, grant — допуск) |  |
| `session_key` | varchar |  | Ключ вкладки |  |
| `heartbeat_at` | timestamp |  | Последняя активность |  |
| `can_edit` | boolean |  | Может редактировать |  |

<a id="files_eds"></a>
#### `files_eds` — Электронные цифровые подписи

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `files_id` | reference | [`files`](#files) | Файлы |  |
| `cms` | longtext |  | ЭЦП |  |
| `cn` | longtext |  | CN |  |
| `fio` | varchar |  | ФИО |  |
| `iin` | varchar |  | ИИН |  |
| `orgname` | longtext |  | Организация |  |
| `bin` | varchar |  | БИН |  |
| `login` | varchar |  | Логин |  |
| `sign_at` | timestamp |  | Дата подписания |  |
| `staff_position_txt` | varchar |  | Должность |  |
| `cms_wo_headers` | longtext |  | ЭЦП для ezsigner.kz | F |

<a id="files_otl"></a>
#### `files_otl` — Одноразовые ссылки

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `files_id` | reference | [`files`](#files) | Файлы |  |
| `user_id` | reference | [`users`](#users) | Пользователь | R |
| `otl` | varchar |  | Одноразовая ссылка | RU |
| `expired_at` | timestamp |  | Ссылка доступна до | R |
| `read_dt` | timestamp |  | Дата чтения |  |
| `url` | varchar |  | Ссылка | F |
| `is_read` | boolean |  | Прочитано |  |

<a id="files_ver"></a>
#### `files_ver` — Версии файлов

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `files_id` | reference | [`files`](#files) | Файлы |  |
| `file_id` | reference | [`files`](#files) | Файл | R |
| `nn` | integer |  | Версия | R |

<a id="filter_cols"></a>
#### `filter_cols` — Колонки фильтров

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `class` | varchar |  | Класс |  |
| `is_default` | boolean |  | По умолчанию |  |

**На неё ссылаются:** `filter_set_dtls.col_id`

<a id="filter_funcs"></a>
#### `filter_funcs` — Функции фильтрации

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `sub_query` | text |  | Подзапрос |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `is_need_data` | boolean |  | Нужны данные |  |
| `input_id` | reference | [`filter_inputs`](#filter_inputs) | Фильтровать вход |  |
| `pg_sub_query` | text |  | Подзапрос PostgreSQL |  |

**На неё ссылаются:** `sla_cnd_pause.func_id`, `sla_cnd_reset.func_id`, `sla_cnd_start.func_id`, `sla_cnd_stop.func_id`

<a id="filter_inputs"></a>
#### `filter_inputs` — Входы фильтра

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `filter_funcs.input_id`

<a id="filter_save_user_triggers"></a>
#### `filter_save_user_triggers` — Триггеры пользовательских фильтров

*модуль `core`; тип `reference`; родитель `filter_save_users` по `parent_id`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `parent_id` | reference | [`filter_save_users`](#filter_save_users) | Родитель |  |
| `process_id` | reference | [`bp_processes`](#bp_processes) | Процесс |  |

**На неё ссылаются:** `filter_su_tr_vars.parent_id`

<a id="filter_save_users"></a>
#### `filter_save_users` — Пользовательские фильтры

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `url` | longtext |  | Ссылка |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `filterset` | longtext |  | Фильтр |  |
| `entity_id` | reference | [`entities`](#entities) | Entity |  |

**На неё ссылаются:** `filter_save_user_triggers.parent_id`

<a id="filter_set_cols"></a>
#### `filter_set_cols` — Колонки в фильтре

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `alias` | varchar |  | Псевдоним | O |
| `title` | varchar |  | Наименование |  |
| `set_id` | reference | [`filter_sets`](#filter_sets) | Фильтр | O |
| `is_advanced` | boolean |  | Дополнительный |  |
| `default_dtl_id` | reference | [`filter_set_dtls`](#filter_set_dtls) | Фильтр по умолчанию |  |
| `nn` | integer |  | Порядковый номер |  |
| `code` | varchar |  | Код |  |
| `ui_comp_id` | reference | [`ui_components`](#ui_components) | UI - Компонент |  |
| `open_detail` | boolean |  | Открывать детализацию |  |
| `export_prefix` | varchar |  | Префикс экспорта |  |
| `open_detail_modal` | boolean |  | Открывать в модальном окне |  |
| `ui_width` | integer |  | Ширина в пикселях |  |
| `def_query_id` | reference | [`queries`](#queries) | Запрос для выбора |  |

<a id="filter_set_dtl_defrefs"></a>
#### `filter_set_dtl_defrefs` — Значения в справочнике по умолчанию в фильтре

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `dtl_id` | reference | [`filter_set_dtls`](#filter_set_dtls) | Деталь |  |
| `id_value` | varchar |  | Id значения |  |

<a id="filter_set_dtls"></a>
#### `filter_set_dtls` — Детализации фильтра

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `set_id` | reference | [`filter_sets`](#filter_sets) | Фильтр | O |
| `entity_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут | O |
| `alias` | varchar |  | Алиас |  |
| `by_child_attr` | boolean |  | По дочернему атрибуту |  |
| `subquery` | text |  | Подзапрос |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `title` | varchar |  | Наименование |  |
| `is_advanced` | boolean |  | Дополнительно |  |
| `col_id` | reference | [`filter_cols`](#filter_cols) | Настройка ширины |  |
| `entity_link_id` | reference | [`entities`](#entities) | Entity Link Id |  |
| `query_id` | reference | [`queries`](#queries) | Выборка |  |
| `code` | varchar |  | Код |  |
| `lookup_page_id` | reference | [`pages`](#pages) | Страница выборки |  |
| `fixed` | boolean |  | Зафиксировать фильтр |  |

**На неё ссылаются:** `filter_set_cols.default_dtl_id`, `filter_set_dtl_defrefs.dtl_id`

<a id="filter_set_users"></a>
#### `filter_set_users` — Фильтры пользователей

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | U |
| `title` | varchar |  | Наименование |  |
| `data` | longtext |  | Данные |  |
| `set_code` | varchar | [`filter_sets`](#filter_sets) (логич.) | Код фильтра |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |

<a id="filter_sets"></a>
#### `filter_sets` — Фильтры

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `entity_id` | reference | [`entities`](#entities) | Entity |  |
| `is_auto` | boolean |  | Автогенерация |  |
| `default_order_attr_id` | reference | [`entity_attrs`](#entity_attrs) | По умолчанию |  |
| `default_order_asc` | boolean |  | Сортировать в порядке A-Z |  |
| `is_req` | boolean |  | Обязательный |  |

**Табличные части:** `filter_set_dtls` → `filter_set_dtls`.`set_id` (Поля); `filter_set_cols` → `filter_set_cols`.`set_id` (Колонки)

**На неё ссылаются:** `filter_set_cols.set_id`, `filter_set_dtls.set_id`, `filter_set_users.set_code`, `pages.filter_set_id`

<a id="filter_su_tr_vars"></a>
#### `filter_su_tr_vars` — Переменные триггеров пользовательских фильтров

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `parent_id` | reference | [`filter_save_user_triggers`](#filter_save_user_triggers) | Родитель |  |
| `process_var_id` | reference | [`bp_process_vars`](#bp_process_vars) | Переменная процесса |  |
| `value_id` | integer |  | Id значения |  |
| `by_value_id` | boolean |  | По значению Id |  |

<a id="fods_collab"></a>
#### `fods_collab` — fods_editor: сеанс совместной правки таблицы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `files_id` | reference | [`files`](#files) | Файл |  |
| `seq` | integer |  | Последний номер пакета |  |
| `saved_seq` | integer |  | Сохранено в файл по пакет |  |
| `snap_seq` | integer |  | Снимок на пакет |  |
| `snap_xml` | longtext |  | Снимок FODS |  |
| `snap_meta` | text |  | Метаданные снимка |  |
| `snap_at` | timestamp |  | Время снимка |  |
| `base_filepath` | varchar |  | Путь файла на момент открытия |  |
| `src_format` | varchar |  | Формат файла |  |
| `last_user_id` | reference | [`users`](#users) | Последний редактор |  |
| `last_op_at` | timestamp |  | Время последней правки |  |
| `saved_at` | timestamp |  | Сохранено |  |
| `saved_by` | reference | [`users`](#users) | Сохранил |  |
| `save_error` | text |  | Ошибка сохранения |  |
| `opened_at` | current_datetime |  | Открыт |  |

<a id="fods_collab_ops"></a>
#### `fods_collab_ops` — fods_editor: журнал пакетов правок

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `files_id` | reference | [`files`](#files) | Файл |  |
| `seq` | integer |  | Номер пакета |  |
| `session_key` | varchar |  | Вкладка |  |
| `bid` | varchar |  | Идентификатор пакета клиента |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `ops` | longtext |  | Операции JSON |  |

<a id="fodt_collab"></a>
#### `fodt_collab` — Совместная правка файла (fodt_editor)

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `files_id` | reference | [`files`](#files) | Файл |  |
| `seq` | integer |  | Последний номер правки |  |
| `saved_seq` | integer |  | Сохранено в файл до номера |  |
| `base_filepath` | varchar |  | Путь файла при открытии/сохранении |  |
| `src_format` | varchar |  | Формат файла |  |
| `frame` | longtext |  | Каркас документа |  |
| `ready` | boolean |  | Готово |  |
| `last_user_id` | reference | [`users`](#users) | Последний редактор |  |
| `last_op_at` | timestamp |  | Последняя правка |  |
| `saved_at` | timestamp |  | Сохранено |  |
| `saved_by` | reference | [`users`](#users) | Сохранил |  |
| `save_error` | text |  | Ошибка сохранения |  |
| `opened_at` | current_datetime |  | Открыто |  |

<a id="fodt_collab_items"></a>
#### `fodt_collab_items` — Блоки документа при совместной правке

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `files_id` | reference | [`files`](#files) | Файл |  |
| `uid` | varchar |  | Идентификатор блока |  |
| `kind` | varchar |  | Раздел (b — текст, иначе раздел стилей) |  |
| `pkey` | varchar |  | Ключ порядка |  |
| `xml` | longtext |  | XML блока |  |
| `seq` | integer |  | Номер правки |  |
| `del_seq` | integer |  | Удалён правкой |  |

<a id="fodt_collab_ops"></a>
#### `fodt_collab_ops` — Журнал правок при совместной правке

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `files_id` | reference | [`files`](#files) | Файл |  |
| `seq` | integer |  | Номер правки |  |
| `session_key` | varchar |  | Ключ вкладки |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `ops` | longtext |  | Правки (JSON) |  |

<a id="fodt_tpl_sessions"></a>
#### `fodt_tpl_sessions` — Сеансы и черновики печатных форм (fodt_editor)

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `exp_template_id` | reference | [`exp_templates`](#exp_templates) | Печатная форма |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `session_key` | varchar |  | Ключ вкладки |  |
| `heartbeat_at` | current_datetime |  | Последняя активность |  |
| `started_at` | current_datetime |  | Открыто |  |
| `draft` | longtext |  | Черновик |  |
| `draft_md5` | varchar |  | MD5 черновика |  |
| `draft_at` | current_datetime |  | Черновик сохранён |  |
| `base_updated_at` | varchar |  | Версия формы при создании черновика |  |

<a id="fodt_tpl_versions"></a>
#### `fodt_tpl_versions` — Версии печатных форм (fodt_editor)

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `exp_template_id` | reference | [`exp_templates`](#exp_templates) | Печатная форма |  |
| `template` | longtext |  | Текст шаблона |  |
| `template_md5` | varchar |  | MD5 шаблона |  |
| `note` | varchar |  | Комментарий |  |

<a id="global_msg"></a>
#### `global_msg` — Глобальные сообщения

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `pk` | varchar |  | PK |  |
| `sender_user_id` | reference | [`users`](#users) | Отправитель |  |
| `send_at` | current_datetime |  | Дата создания |  |
| `msg` | longtext |  | Сообщение |  |
| `file_id` | reference | [`files`](#files) | Файл |  |
| `reply_to` | reference | [`global_msg`](#global_msg) | Ответ на |  |

**Табличные части:** `global_msg_tagged` → `global_msg_tagged`.`global_msg_id` (Тегнутые пользователи)

**На неё ссылаются:** `global_msg.reply_to`, `global_msg_tagged.global_msg_id`

<a id="global_msg_tagged"></a>
#### `global_msg_tagged` — Тегнутые пользователи

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `global_msg_id` | reference | [`global_msg`](#global_msg) | Глобальные сообщения |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `readed` | boolean |  | Прочитано |  |
| `read_at` | timestamp |  | Дата прочтения |  |

<a id="holding"></a>
#### `holding` — Холдинг

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `is_delete` | boolean |  | Пометка на удаление |  |
| `kod` | varchar |  | Код компании |  |

**На неё ссылаются:** `users_companies.holding_id`

<a id="hr_position"></a>
#### `hr_position` — Должность

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `parent_id` | reference | [`hr_position`](#hr_position) | Родитель |  |
| `is_arch` | boolean |  | В архиве |  |
| `dont_use` | boolean |  | Не использовать |  |
| `greydy_id` | reference | `its_greydy` | Грейд |  |
| `level_id` | reference | [`hr_position_level`](#hr_position_level) | Уровень |  |
| `type` | varchar |  | Вид персонала |  |
| `hr_position_family_id` | reference | [`hr_position_family`](#hr_position_family) | Семейство должностей |  |

**На неё ссылаются:** `hr_position.parent_id`, `staff_position.hr_position_id`

<a id="hr_position_family"></a>
#### `hr_position_family` — Семейство должностей

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `is_delete` | boolean |  | Пометка на удаление |  |

**На неё ссылаются:** `hr_position.hr_position_family_id`, `users_companies.position_family_id`

<a id="hr_position_level"></a>
#### `hr_position_level` — Уровень должности

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `hr_position.level_id`, `users_companies.position_level_id`

<a id="im_types"></a>
#### `im_types` — im_types

*модуль `core`; тип `table`*

_Прикладных полей нет (только системные)._

<a id="imp_fields"></a>
#### `imp_fields` — Поля импорта

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `entity_id` | reference | [`entities`](#entities) | Entity |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `alias` | varchar |  | Псевдоним |  |
| `is_auto` | boolean |  | Автоматически создан |  |

<a id="imp_task_rows"></a>
#### `imp_task_rows` — Записи

*модуль `core`; тип `table`; родитель `imp_task_rows` по `task_id`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `task_id` | reference | [`imp_tasks`](#imp_tasks) | Задача |  |
| `f1 … f70` | varchar |  | Колонки импортируемой строки (70 полей varchar) |  |
| `data` | text |  | Данные |  |
| `nn` | integer |  |  |  |

**На неё ссылаются:** `accounts.imp_task_row_id`

<a id="imp_tasks"></a>
#### `imp_tasks` — Задачи по импорту

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `filename` | varchar |  | Имя файла |  |

**На неё ссылаются:** `imp_task_rows.task_id`

<a id="inagro_division"></a>
#### `inagro_division` — inagro_division

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `kod` | varchar |  | Kod |  |
| `is_delete` | boolean |  | Пометка на удаление |  |
| `user_id` | reference | [`users`](#users) | Согласующий |  |

<a id="inagro_top"></a>
#### `inagro_top` — Inagro top

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `is_delete` | boolean |  | Пометка на удаление |  |

**Табличные части:** `inagro_top_greydy` → `inagro_top_greydy`.`inagro_top_id` (inagro_top_greydy)

**На неё ссылаются:** `inagro_top_greydy.inagro_top_id`, `users_companies.inagro_top_id`

<a id="inagro_top_greydy"></a>
#### `inagro_top_greydy` — Грейды inagro top

*модуль `core`; тип `document`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Описание |  |
| `code` | varchar |  | Номер документа |  |
| `inagro_top_id` | reference | [`inagro_top`](#inagro_top) | inagro_top |  |
| `graydy_id` | reference | `its_greydy` | Грейд |  |

<a id="its_cognos_matrix"></a>
#### `its_cognos_matrix` — Матрица согласования по доступу в Cognos

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `user_id` | reference | [`users`](#users) | Согласующий |  |

<a id="its_contr"></a>
#### `its_contr` — Табличная часть Сущность №13

*модуль `core`; тип `table`*

_Прикладных полей нет (только системные)._

<a id="its_d_hr_termination"></a>
#### `its_d_hr_termination` — Увольнения

*модуль `core`; тип `its_req`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `company_id` | reference | [`companies`](#companies) | Организация |  |
| `staff_position_id` | reference | [`staff_position`](#staff_position) | Должность |  |
| `project_id` | reference | [`projects`](#projects) | Проект |  |
| `docnum` | varchar |  | Номер документа | F |
| `is_archive` | boolean |  | Архив | F |
| `enable_dt` | timestamp |  | Дата включения | F |
| `parent_row_uuid` | varchar |  | Родительская запись | F |
| `initial_req_uuid` | varchar |  | Начальная заявка | F |
| `editor_user_id` | reference | [`users`](#users) | Редактор | F |
| `doc_at` | date |  | Дата подписания | F |
| `representative_id` | reference | [`users`](#users) |  |  |
| `child_count` | integer |  | Количество дочерних записей | F |
| `req_id` | reference | `its_req` | Заявка |  |
| `stat_id` | reference | `its_req_stat` | Статус | F |
| `stat_button_color` | varchar |  | Цвет статуса | F |
| `users_companies_id` | reference | [`users_companies`](#users_companies) | Сотрудник |  |
| `is_favor` | boolean |  | Избранное | F |

<a id="its_event_type"></a>
#### `its_event_type` — Вид события

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

<a id="its_overdue_tasks"></a>
#### `its_overdue_tasks` — Просроченные задачи

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `users_id` | reference | [`users`](#users) | Users |  |
| `process` | varchar |  | Наименование процесса | R |
| `due_date` | date |  | Срок задачи | R |
| `tasks_id` | reference | [`tasks`](#tasks) | Задача | R |
| `email` | varchar |  | Email | R |
| `entity_code` | varchar |  | Код сущности | R |
| `this_id` | integer |  | ID заявки | R |
| `status` | boolean |  | Задача согласована |  |
| `link` | varchar |  | Ссылка на задачу |  |
| `blocked` | boolean |  | Было отправлено на блокировку |  |

<a id="its_pe_item"></a>
#### `its_pe_item` — Вид груза

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

<a id="its_pe_ts"></a>
#### `its_pe_ts` — Тип ТС

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `icon` | varchar |  | Icon |  |

<a id="its_r_cli_contract_signplace"></a>
#### `its_r_cli_contract_signplace` — Место (площадка) подписания договора

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

<a id="its_r_etks"></a>
#### `its_r_etks` — Единый тарифно-квалификационный справочник работ

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

<a id="its_r_out_cover"></a>
#### `its_r_out_cover` — Шаблон сопроводительного письма

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `fodt_template` | longtext |  | Шаблон FODT |  |

<a id="its_r_staff_working_hours"></a>
#### `its_r_staff_working_hours` — Режим работы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `hours_` | double |  | Часы |  |
| `tariff_rate` | double |  | Тарифная ставка |  |

<a id="its_r_test01"></a>
#### `its_r_test01` — its_r_test01

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

<a id="j_s_plugins"></a>
#### `j_s_plugins` — Плагины

*модуль `core`; тип `table`*

_Прикладных полей нет (только системные)._

<a id="job_titles"></a>
#### `job_titles` — Должности

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `title_kk` | varchar |  | Наименование (каз) |  |
| `title_dp` | varchar |  | Дат. падеж |  |
| `title_tp` | varchar |  | Тв. падеж |  |
| `title_rp` | varchar |  | Род. падеж |  |
| `title_kk_dp` | varchar |  | Дат. падеж (каз) |  |
| `title_kk_tp` | varchar |  | Тв. падеж (каз) |  |
| `title_kk_rp` | varchar |  | Род. падеж (каз) |  |
| `nn` | integer |  | Сортировка |  |

**На неё ссылаются:** `users.job_title_id`

<a id="k2unit_test_accounts"></a>
#### `k2unit_test_accounts` — Счета

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `bal` | double |  | Баланс |  |
| `code` | varchar |  | Code | UO |
| `title` | varchar |  | Title |  |
| `accountid` | integer |  | Id счета |  |

<a id="langs"></a>
#### `langs` — Языки

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование |  |

<a id="last_password"></a>
#### `last_password` — Предыдущие пароли

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `pwd` | varchar |  | Пароль |  |

<a id="ldap_group_roles"></a>
#### `ldap_group_roles` — Группы LDAP и Роли

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `group_id` | reference | [`ldap_groups`](#ldap_groups) | Группа |  |
| `role_id` | reference | [`roles`](#roles) | Role |  |
| `is_active` | boolean |  | Активен |  |

<a id="ldap_groups"></a>
#### `ldap_groups` — Группы LDAP

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `cn` | varchar |  | CN |  |
| `dn` | varchar |  | DN | U |
| `description` | varchar |  | Описание |  |
| `samaccountname` | varchar |  | Sam Account Name |  |
| `ldap_id` | reference | [`ldaps`](#ldaps) | LDAP |  |
| `is_active` | boolean |  | Активен |  |

**На неё ссылаются:** `ldap_group_roles.group_id`, `ldap_person_groups.group_id`

<a id="ldap_person_groups"></a>
#### `ldap_person_groups` — Группы Персон в LDAP

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `person_id` | reference | [`ldap_persons`](#ldap_persons) | Person |  |
| `group_id` | reference | [`ldap_groups`](#ldap_groups) | Группа |  |
| `is_active` | boolean |  | Активен |  |

<a id="ldap_persons"></a>
#### `ldap_persons` — LDAP Персоны

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `cn` | varchar |  | CN |  |
| `manager` | varchar |  | Менеджер |  |
| `title` | varchar |  | Наименование |  |
| `company` | varchar |  | Компания |  |
| `department` | varchar |  | Отдел |  |
| `dn` | varchar |  | DN | U |
| `mail` | varchar |  | Почта |  |
| `description` | varchar |  | Описание |  |
| `telephonenumber` | varchar |  | Номер телефона |  |
| `homepage` | varchar |  | Домашняя страница |  |
| `displayname` | varchar |  | Отображаемое имя |  |
| `samaccountname` | varchar |  | Sam Account Name |  |
| `ldap_id` | reference | [`ldaps`](#ldaps) | LDAP |  |
| `is_active` | boolean |  | Активен |  |
| `manager_id` | reference | [`ldap_persons`](#ldap_persons) | Менеджер |  |
| `eattr1 … eattr4` | varchar |  | Доп. атрибуты LDAP |  |
| `user_account_control` | integer |  | Польз. контроль |  |

**На неё ссылаются:** `ldap_person_groups.person_id`, `ldap_persons.manager_id`

<a id="ldaps"></a>
#### `ldaps` — LDAPs

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `admin_username` | varchar |  | Логин пользователя |  |
| `admin_password` | varchar |  | Пароль пользователя |  |
| `person_dn` | varchar |  | DN Пользователей |  |
| `host` | varchar |  | Хост |  |
| `pre` | varchar |  | Pre |  |
| `update_roles` | boolean |  | Обновлять роли |  |
| `krb_cfg` | text |  | Настройки Kerberos |  |
| `realm` | varchar |  | Realm |  |

**На неё ссылаются:** `ldap_groups.ldap_id`, `ldap_persons.ldap_id`, `user_roles.ldap_id`, `users.ldap_id`

<a id="list_values"></a>
#### `list_values` — List Values

*модуль `core`; тип `reference`; родитель `lists` по `list_id`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `list_id` | reference | [`lists`](#lists) | List | R |
| `title` | varchar |  | Наименование |  |
| `value` | varchar |  | Значение |  |

<a id="lists"></a>
#### `lists` — Lists

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | U |

**На неё ссылаются:** `entity_attrs.list_id`, `entity_cus_attrs.list_id`, `entity_type_attrs.list_id`, `list_values.list_id`

<a id="locked_rows"></a>
#### `locked_rows` — Заблокированные записи

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_uuid` | varchar |  | Entity UUID | U |
| `unlocked_user_id` | reference | [`users`](#users) | Разблокировано для пользователя |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |

<a id="login_logs"></a>
#### `login_logs` — Журнал входа пользователей

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `login_type` | integer |  | Тип входа |  |
| `extime` | current_datetime |  | Ex Time |  |
| `login_type_txt` | varchar |  | Текст типа входа | F |
| `device_token` | varchar |  | Device Token |  |
| `x_real_ip` | varchar |  | IP address |  |

<a id="login_type"></a>
#### `login_type` — Тип входа

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code_int` | integer |  | Код | UO |

<a id="lowcode"></a>
#### `lowcode` — Low code

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**Табличные части:** `lowcode_n` → `lowcode_n`.`lowcode_id` (Low code example)

**На неё ссылаются:** `lowcode_n.lowcode_id`

<a id="lowcode_n"></a>
#### `lowcode_n` — Low code example

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `lowcode_id` | reference | [`lowcode`](#lowcode) | Low code |  |
| `txt` | longtext |  | Low code text | R |
| `code` | varchar |  | Идентификатор |  |
| `nn` | integer |  | Порядок | R |
| `title` | varchar |  | Наименование |  |

**Табличные части:** `lowcode_n_attr` → `lowcode_n_attr`.`lowcode_n_id` (Связать с атрибутом)

**На неё ссылаются:** `lowcode_n_attr.lowcode_n_id`

<a id="lowcode_n_attr"></a>
#### `lowcode_n_attr` — Связать с атрибутом

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `lowcode_n_id` | reference | [`lowcode_n`](#lowcode_n) | Low code example |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут | R |
| `code` | varchar |  | Code |  |

<a id="lua_autoloads"></a>
#### `lua_autoloads` — Автозагрузка LUA

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `warning_text` | longtext |  | Предупреждение |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `script` | longtext |  | Script |  |
| `nn` | integer |  | Порядок |  |
| `is_active` | boolean |  | Активен |  |

<a id="luas"></a>
#### `luas` — Luas

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `warning_text` | longtext |  | Текст предупреждения |  |
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование |  |
| `script` | text |  |  | R |
| `module_id` | reference | [`modules`](#modules) | Модуль | R |

<a id="mcp_datatype"></a>
#### `mcp_datatype` — Типы данных MCP

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `mcp_method_input.datatype_id`, `mcp_object_attr.datatype_id`

<a id="mcp_instruction"></a>
#### `mcp_instruction` — MCP instruction

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование | R |
| `code` | varchar |  | Код | RUO |
| `instructions` | longtext |  | Инструкции | R |

**Табличные части:** `mcp_instruction_role` → `mcp_instruction_role`.`mcp_instruction_id` (Роли)

**На неё ссылаются:** `mcp_instruction_role.mcp_instruction_id`

<a id="mcp_instruction_role"></a>
#### `mcp_instruction_role` — Роли

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `mcp_instruction_id` | reference | [`mcp_instruction`](#mcp_instruction) | MCP instruction |  |
| `role_id` | reference | [`roles`](#roles) | Роли | R |

<a id="mcp_log"></a>
#### `mcp_log` — mcp_log

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `data` | longtext |  |  |  |
| `outp` | boolean |  |  |  |

<a id="mcp_method"></a>
#### `mcp_method` — Методы MCP

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `dscr` | longtext |  | Описание |  |
| `bp_process_id` | reference | [`bp_processes`](#bp_processes) | Бизнес-процесс |  |
| `is_disabled` | boolean |  | Выключен |  |

**Табличные части:** `mcp_method_input` → `mcp_method_input`.`mcp_method_id` (Входные параметры); `mcp_method_role` → `mcp_method_role`.`mcp_method_id` (Роли MCP метода)

**На неё ссылаются:** `mcp_method_input.mcp_method_id`, `mcp_method_role.mcp_method_id`

<a id="mcp_method_input"></a>
#### `mcp_method_input` — Входные параметры

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `mcp_method_id` | reference | [`mcp_method`](#mcp_method) | Методы MCP |  |
| `param` | varchar |  | Параметр | R |
| `rq` | boolean |  | Обязательно? |  |
| `datatype_id` | reference | [`mcp_datatype`](#mcp_datatype) | Тип данных | R |
| `dscr` | longtext |  | Описание |  |
| `object_id` | reference | [`mcp_object`](#mcp_object) | Объект |  |
| `is_array` | boolean |  | Массив |  |
| `code` | varchar |  | Уникальный код | UO |

<a id="mcp_method_role"></a>
#### `mcp_method_role` — Роли MCP метода

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `mcp_method_id` | reference | [`mcp_method`](#mcp_method) | Методы MCP |  |
| `role_id` | reference | [`roles`](#roles) | Роль | R |
| `code` | varchar |  | Уникальный код записи | UO |

<a id="mcp_oauth_clients"></a>
#### `mcp_oauth_clients` — MCP OAuth — Клиенты

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `client_id` | varchar |  | Client ID |  |
| `client_name` | varchar |  | Наименование клиента |  |
| `redirect_uris` | jsonb |  | Redirect URI |  |
| `disabled` | boolean |  | Отключен |  |
| `dynamic` | boolean |  | Динамический клиент |  |

<a id="mcp_oauth_codes"></a>
#### `mcp_oauth_codes` — MCP OAuth — Коды авторизации

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code_hash` | varchar |  | Хэш кода |  |
| `ticket_hash` | varchar |  | Хэш ticket |  |
| `grant_uuid` | uuid |  | UUID grant |  |
| `used_at` | timestamp |  | Использован |  |
| `expires_at` | timestamp |  | Срок действия |  |

<a id="mcp_oauth_grants"></a>
#### `mcp_oauth_grants` — MCP OAuth — Разрешения

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `grant_uuid` | uuid |  | UUID grant |  |
| `client_id` | varchar |  | Client ID |  |
| `user_id` | integer |  | Пользователь ID |  |
| `resource` | varchar |  | Resource |  |
| `scope` | varchar |  | Scope |  |
| `revoked_at` | timestamp |  | Отозван |  |
| `expires_at` | timestamp |  | Срок действия |  |

<a id="mcp_oauth_requests"></a>
#### `mcp_oauth_requests` — MCP OAuth — Запросы авторизации

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `ticket_hash` | varchar |  | Хэш ticket |  |
| `client_id` | varchar |  | Client ID |  |
| `redirect_uri` | text |  | Redirect URI |  |
| `resource` | text |  | Resource |  |
| `scope` | varchar |  | Scope |  |
| `state` | text |  | State |  |
| `challenge` | varchar |  | PKCE challenge |  |
| `browser_hash` | varchar |  | Browser hash |  |
| `csrf_hash` | varchar |  | CSRF hash |  |
| `user_id` | integer |  | Пользователь ID |  |
| `completed` | boolean |  | Завершен |  |
| `expires_at` | timestamp |  | Срок действия |  |

<a id="mcp_oauth_settings"></a>
#### `mcp_oauth_settings` — MCP OAuth — Настройки

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `issuer` | varchar |  | Issuer |  |
| `resource` | text |  | Resource |  |
| `original_mcp_sha256` | varchar |  | SHA256 исходного MCP |  |

<a id="mcp_oauth_test_runs"></a>
#### `mcp_oauth_test_runs` — MCP OAuth — Тестовые запуски

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `status` | varchar |  | Статус |  |
| `result` | jsonb |  | Результат |  |

<a id="mcp_oauth_tokens"></a>
#### `mcp_oauth_tokens` — MCP OAuth — Токены

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `token_hash` | varchar |  | Хэш токена |  |
| `grant_uuid` | uuid |  | UUID grant |  |
| `kind` | varchar |  | Тип |  |
| `used_at` | timestamp |  | Использован |  |
| `expires_at` | timestamp |  | Срок действия |  |

<a id="menus"></a>
#### `menus` — Menus

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `page_id` | reference | [`pages`](#pages) | Страница |  |
| `title` | varchar |  | Наименование | R |
| `by_url` | boolean |  | По Ссылке |  |
| `url` | varchar |  | Ссылка |  |
| `by_process` | boolean |  | По процессу |  |
| `bp_process_id` | reference | [`bp_processes`](#bp_processes) | Процесс |  |
| `id_hi` | reference | [`menus`](#menus) | Верхнее меню |  |
| `active` | boolean |  | Активна |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |
| `code` | varchar |  | Код | O |
| `icon` | varchar |  | Icon |  |
| `position` | integer |  | Позиция |  |
| `mobile_code` | varchar |  | Код для мобильного приложения |  |
| `weight` | integer |  | Dtc |  |

**Табличные части:** `role_menus` → `role_menus`.`menu_id` (Роли)

**На неё ссылаются:** `menus.id_hi`, `reports.menu_id`, `role_menus.menu_id`

<a id="modules"></a>
#### `modules` — Модули

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `url_prefix` | varchar |  | Префикс URL |  |
| `img_file_id` | reference | [`files`](#files) | Картинка файл |  |
| `for_cloud` | boolean |  | Для облака |  |
| `role_id` | reference | [`roles`](#roles) | Роль по умолчанию |  |
| `is_active` | boolean |  | Модуль активен |  |
| `db_schema_id` | reference | [`db_schema`](#db_schema) | Схема по умолчанию |  |
| `readme` | longtext |  | Полное описание (MD) модуля |  |

**Табличные части:** `user_module_dev` → `user_module_dev`.`module_id` (Разработчики)

**На неё ссылаются:** `acc_cls.module_id`, `angular_widget.module_id`, `bp_actors.module_id`, `bp_processes.module_id`, `brm_rules.module_id`, `crontab.module_id`, `dashboards.module_id`, `detail_queries.module_id`, `dirs.module_id`, `entities.module_id`, `entity_attrs.module_id`, `luas.module_id`, `menus.module_id`, `pages.module_id`, `params.module_id`, `queries.module_id`, `reports.module_id`, `rest_services.module_id`, `roles.module_id`, `user_module_dev.module_id`, `websocket_scripts.module_id`, `widgets.module_id`

<a id="months_cls"></a>
#### `months_cls` — Месяцы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `nn` | integer |  | NN |  |

<a id="nationality"></a>
#### `nationality` — Национальности

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

<a id="notifications"></a>
#### `notifications` — Notifications

*модуль `core`; тип `document`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `manager_id` | reference | [`users`](#users) | Manager |  |
| `percent` | integer |  | Percent |  |
| `is_closed` | boolean |  | Is Closed |  |
| `task_id` | reference | [`tasks`](#tasks) | Задача |  |
| `url` | varchar |  | Ссылка |  |
| `posted` | boolean |  | Проведен |  |
| `badge_to_entity_id` | reference | [`entities`](#entities) | Бэйдж для сущности |  |
| `move_id` | reference | [`acc_moves`](#acc_moves) | Движение |  |
| `html` | longtext |  | HTML |  |

<a id="notify_term"></a>
#### `notify_term` — Сроки оповещений

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `dd` | integer |  | Дней |  |

**На неё ссылаются:** `task_approve_t_s_term.term_id`

<a id="notify_term_km"></a>
#### `notify_term_km` — Сроки оповещений по контакт менеджера

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `dd` | integer |  | Дней |  |
| `title` | varchar |  | Наименование |  |

<a id="ollama_lua_method"></a>
#### `ollama_lua_method` — ollama_lua_method

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование | R |
| `code` | varchar |  | Код | RUO |
| `example` | longtext |  |  | R |

<a id="openssh_private_key"></a>
#### `openssh_private_key` — openssh_private_key

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Code |  |
| `key` | longtext |  | Key |  |

<a id="orgdep"></a>
#### `orgdep` — Подразделение

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | U |
| `dep_id` | reference | [`deps`](#deps) | Филиал |  |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `users.orgdep_id`

<a id="page_card"></a>
#### `page_card` — Карты страниц

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Описание |  |
| `page_id` | reference | [`pages`](#pages) | Страница |  |
| `card_id` | reference | [`ui_card`](#ui_card) | Карточка |  |
| `nn` | integer |  | Порядок |  |

**Табличные части:** `page_card_ds` → `page_card_ds`.`page_card_id` (Источники данных)

**На неё ссылаются:** `page_card_ds.page_card_id`

<a id="page_card_ds"></a>
#### `page_card_ds` — Связь с источниками данных

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `card_ds_id` | reference | [`ui_card_ds`](#ui_card_ds) | Источник |  |
| `by_detail_query_id` | boolean |  | По детали запросу |  |
| `detail_query_id` | reference | [`detail_queries`](#detail_queries) | Запрос |  |
| `page_card_id` | reference | [`page_card`](#page_card) | Page Card |  |

**Табличные части:** `page_card_ds_field` → `page_card_ds_field`.`page_card_ds_id` (Поля)

**На неё ссылаются:** `page_card_ds_field.page_card_ds_id`

<a id="page_card_ds_field"></a>
#### `page_card_ds_field` — Page card datasource fields

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `page_card_ds_id` | reference | [`page_card_ds`](#page_card_ds) | Page Card DataSource |  |
| `ui_card_ds_field_id` | reference | [`ui_card_ds_field`](#ui_card_ds_field) | UI Card DataSource Field |  |
| `detail_query_field_id` | reference | [`detail_query_field`](#detail_query_field) | Поле запроса |  |

<a id="page_cus_block_places"></a>
#### `page_cus_block_places` — Места для кастомных блоков страниц

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `entity_type_pc_block.place_id`, `page_cus_blocks.place_id`

<a id="page_cus_blocks"></a>
#### `page_cus_blocks` — Кастомные вставки в страницу

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `page_id` | reference | [`pages`](#pages) | Страница | R |
| `template` | longtext |  | Шаблон |  |
| `place_id` | reference | [`page_cus_block_places`](#page_cus_block_places) | Место | R |
| `entity_id` | integer |  | Сущность | F |
| `angular_template` | longtext |  | Angular Template |  |

<a id="page_links"></a>
#### `page_links` — Ссылки к страницам

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | U |
| `title` | varchar |  | Наименование |  |
| `page_id` | reference | [`pages`](#pages) | Страница | O |
| `linked_page_id` | reference | [`pages`](#pages) | Ссылка на страницу | O |

<a id="page_menu"></a>
#### `page_menu` — Меню на странице

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `nn` | integer |  | Порядок |  |
| `page_id` | reference | [`pages`](#pages) | Страница |  |
| `parent_id` | reference | [`page_menu`](#page_menu) | Родительское меню |  |
| `angular_menu_id` | reference | [`angular_menu`](#angular_menu) | Angular Меню |  |
| `bp_process_id` | reference | [`bp_processes`](#bp_processes) | Запустить бизнес-процесс |  |
| `url` | varchar |  | Url |  |
| `icon` | varchar |  | Класс Иконки |  |
| `icon_value` | varchar |  | Значение иконки |  |
| `roles` | longtext |  | Роли | F |
| `its_kb_page_id` | reference | `its_kb_page` | Открыть страницу в базе знаний |  |
| `svg_url` | varchar |  | SVG иконка |  |

**Табличные части:** `page_menu_role` → `page_menu_role`.`page_menu_id` (Меню доступно следующим ролям)

**На неё ссылаются:** `page_menu.parent_id`, `page_menu_role.page_menu_id`

<a id="page_menu_role"></a>
#### `page_menu_role` — Меню доступно следующим ролям

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `page_menu_id` | reference | [`page_menu`](#page_menu) | Меню на странице |  |
| `role_id` | reference | [`roles`](#roles) | Роль | R |
| `code` | varchar |  | Код | UO |

<a id="page_param_cls"></a>
#### `page_param_cls` — Классификатор параметров страниц

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `help_html` | longtext |  | Помощь |  |

**На неё ссылаются:** `page_params.cls_id`

<a id="page_params"></a>
#### `page_params` — Параметры страниц

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `cls_id` | reference | [`page_param_cls`](#page_param_cls) | Параметр |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `value` | varchar |  | Значение |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `page_id` | reference | [`pages`](#pages) | Страница |  |

<a id="page_tpls"></a>
#### `page_tpls` — Шаблоны страниц

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `template` | longtext |  | Шаблон |  |
| `template3` | longtext |  | Шаблон v3 |  |
| `angular_template` | longtext |  | Angular Шаблон |  |
| `angular_json` | longtext |  | Angular Логика |  |

**На неё ссылаются:** `entity_types.detail_page_tpl_id`, `entity_types.list_page_tpl_id`, `entity_types_pagegen.page_tpl_id`, `pages.tpl_id`

<a id="page_type_js"></a>
#### `page_type_js` — page_type_js

*модуль `core`; тип `table`*

_Прикладных полей нет (только системные)._

<a id="page_types"></a>
#### `page_types` — Типы страниц

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `controller` | varchar |  | Controller |  |

**На неё ссылаются:** `entity_types_pagegen.page_type_id`, `pages.page_type_id`

<a id="pages"></a>
#### `pages` — Страницы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `template3` | longtext |  | Шаблон3 |  |
| `icon3` | varchar |  | Icon3 |  |
| `dscr` | varchar |  | Описание |  |
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование |  |
| `url` | varchar |  | Ссылка | R |
| `templateurl` | varchar |  | Ссылка на шаблон |  |
| `template` | longtext |  | Шаблон |  |
| `db_template` | boolean |  | Шаблон в базе |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |
| `is_cache` | boolean |  | Кеширование |  |
| `icon` | varchar |  |  |  |
| `query_id` | reference | [`queries`](#queries) | Запрос |  |
| `detail_id` | reference | [`details`](#details) | Деталь |  |
| `entity_id` | reference | [`entities`](#entities) | Entity | O |
| `page_type_id` | reference | [`page_types`](#page_types) | Вид страницы | R |
| `filter_set_id` | reference | [`filter_sets`](#filter_sets) | Фильтр |  |
| `is_auto` | boolean |  | Автогенерация |  |
| `tpl_id` | reference | [`page_tpls`](#page_tpls) | Шаблон |  |
| `angular_template` | longtext |  | HTML |  |
| `angular_json` | longtext |  | Логика |  |
| `angular_widget_id` | reference | [`angular_widget`](#angular_widget) | Angular Widget |  |

**Табличные части:** `page_cus_blocks` → `page_cus_blocks`.`page_id` (Кастомные блоки); `page_links` → `page_links`.`page_id` (Связанные страницы); `page_params` → `page_params`.`page_id` (Параметры страницы); `pages_ui_blocks` → `pages_ui_blocks`.`pages_id` (Блоки в странице)

**На неё ссылаются:** `admin_menu_item.page_id`, `bp_points.usertask_page_id`, `cus_pages.page_id`, `dashboards_ava_page.page_id`, `dashboards_page.page_id`, `entities.detail_page_id`, `entities.list_page_id`, `entities.lookup_page_id`, `entity_types.detail_page_id`, `entity_types.list_page_id`, `filter_set_dtls.lookup_page_id`, `menus.page_id`, `page_card.page_id`, `page_cus_blocks.page_id`, `page_links.linked_page_id`, `page_links.page_id`, `page_menu.page_id`, `page_params.page_id`, `pages_ui_blocks.pages_id`, `public_pages.page_id`, `report_page.page_id`, `reports.page_id`, `role_pages.page_id`, `roles.home_page_id`, `ui_comp_params.lookup_page_id`, `ui_quick_action.page_id`

<a id="pages_ui_blocks"></a>
#### `pages_ui_blocks` — Блоки в странице

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `header_title` | varchar |  | Заголовок |  |
| `is_auto` | boolean |  | Создана автоматически |  |
| `ui_block_tpl_id` | reference | [`ui_block_tpl`](#ui_block_tpl) | Шаблон UI-Блока |  |
| `pages_id` | reference | [`pages`](#pages) | Страницы | R |
| `nn` | integer |  | Порядок | R |
| `angular_template` | longtext |  | Angular Template |  |
| `ui_width_id` | reference | [`ui_widths`](#ui_widths) | Ширина |  |
| `ng_if` | longtext |  | Angular If |  |
| `ng_disabled` | longtext |  | Angular Disabled |  |
| `copied_from` | varchar |  | Скопировано из |  |

**Табличные части:** `pages_ui_blocks_n` → `pages_ui_blocks_n`.`pages_ui_blocks_id` (Элементы внутри блока страницы)

**На неё ссылаются:** `pages_ui_blocks_n.block_id`, `pages_ui_blocks_n.pages_ui_blocks_id`

<a id="pages_ui_blocks_n"></a>
#### `pages_ui_blocks_n` — Элементы внутри блока страницы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `pages_ui_blocks_id` | reference | [`pages_ui_blocks`](#pages_ui_blocks) | Блоки в странице |  |
| `angular_html` | longtext |  | Angular HTML |  |
| `nn` | integer |  | Порядок | R |
| `t_id` | reference | [`pages_ui_blocks_n_t`](#pages_ui_blocks_n_t) | Тип | R |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `block_id` | reference | [`pages_ui_blocks`](#pages_ui_blocks) | Блок |  |
| `tp_id` | reference | [`table_parts`](#table_parts) | Табличная часть |  |
| `logic` | longtext |  | Логика |  |
| `entity_id` | reference | [`entities`](#entities) | Entity ID | F |
| `code` | varchar |  | Код | UO |
| `ui_comp_id` | reference | [`ui_components`](#ui_components) | Компонент |  |
| `attr_autosave` | boolean |  | Автосохранение |  |
| `ui_width_id` | reference | [`ui_widths`](#ui_widths) | Ширина |  |

**Табличные части:** `pages_ui_blocks_n_tpv` → `pages_ui_blocks_n_tpv`.`pages_ui_blocks_n_id` (Параметры табличной части); `pages_ui_blocks_n_cpv` → `pages_ui_blocks_n_cpv`.`pages_ui_blocks_n_id` (Параметры компонента)

**На неё ссылаются:** `pages_ui_blocks_n_cpv.pages_ui_blocks_n_id`, `pages_ui_blocks_n_tpv.pages_ui_blocks_n_id`

<a id="pages_ui_blocks_n_cpv"></a>
#### `pages_ui_blocks_n_cpv` — Параметры компонента

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `pages_ui_blocks_n_id` | reference | [`pages_ui_blocks_n`](#pages_ui_blocks_n) | Элементы внутри блока страницы | O |
| `param_id` | reference | [`ui_comp_params`](#ui_comp_params) | Параметр | RO |
| `value` | varchar |  | Значение | R |
| `id_value` | integer |  | Значение ID для удобства заполнения в UI |  |

<a id="pages_ui_blocks_n_t"></a>
#### `pages_ui_blocks_n_t` — Вид элемента

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `pages_ui_blocks_n.t_id`

<a id="pages_ui_blocks_n_tpv"></a>
#### `pages_ui_blocks_n_tpv` — Параметры табличной части

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `pages_ui_blocks_n_id` | reference | [`pages_ui_blocks_n`](#pages_ui_blocks_n) | Элементы внутри блока страницы | O |
| `param_id` | reference | [`table_part_params`](#table_part_params) | Параметр | RO |
| `value` | varchar |  | Значение | R |
| `id_value` | integer |  | ID значение(для удобства UI) |  |

<a id="param_ref_value"></a>
#### `param_ref_value` — Справочник значений

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RO |
| `title` | varchar |  | Наименование |  |
| `param_id` | reference | [`params`](#params) | Параметр | RO |
| `value` | varchar |  | Значение |  |

<a id="params"></a>
#### `params` — Parameters

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `is_ui` | boolean |  | Доступен в UI |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `for_user` | boolean |  | Для пользователя |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |
| `value` | longtext |  | Значение |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `component_id` | reference | [`ui_components`](#ui_components) | Component |  |
| `entity_link_id` | reference | [`entities`](#entities) | Сущность |  |
| `encrypt` | boolean |  | Зашифровать параметр |  |

**На неё ссылаются:** `custom_params.param_id`, `domain_param_values.param_id`, `param_ref_value.param_id`, `role_params.param_id`, `user_params.param_id`

<a id="password_policy"></a>
#### `password_policy` — Парольная политика

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование | R |
| `has_lowercase` | boolean |  | Строчные буквы |  |
| `has_uppercase` | boolean |  | Заглавные буквы |  |
| `has_digits` | boolean |  | Цифровые значения |  |
| `has_specchars` | boolean |  | Спец символы |  |
| `has_seq` | boolean |  | Запрещены клавиатурные последовательности |  |
| `min_len` | double |  | Минимальная длина для пользователя | R |
| `min_len_spec` | double |  | Минимальная длина для спец. учетной записи | R |
| `uniq_cnt` | double |  | Сколько раз пароль не должен повторять предыдущие пароли | R |
| `is_default` | boolean |  | По умолчанию | F |
| `temp_exp_min` | double |  | Срок действия временного пароля в минутах | R |
| `exp_day` | double |  | Срок действия пароля в днях | R |

<a id="password_resets"></a>
#### `password_resets` — Сбросы паролей

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `token` | varchar |  |  |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |

<a id="patch_in"></a>
#### `patch_in` — Принятые патчи

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | U |
| `ext_patch_out` | integer |  | Номер сформированного патча |  |
| `file_code` | varchar |  | Код файла |  |
| `file_filename` | varchar |  | Имя файла |  |
| `file_id` | reference | [`files`](#files) | Файл |  |
| `title` | varchar |  | Наименование |  |
| `dscr` | text |  | Описание патча |  |

**Табличные части:** `patch_in_obj` → `patch_in_obj`.`patch_in_id` (Объекты)

**На неё ссылаются:** `patch_in_obj.patch_in_id`

<a id="patch_in_obj"></a>
#### `patch_in_obj` — Объекты принятых патчей

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `object_code` | varchar |  | Код объекта |  |
| `patch_in_id` | reference | [`patch_in`](#patch_in) | Id принятого патча |  |
| `title` | varchar |  | Наименование |  |
| `backup_id_object` | integer |  | Резерв. ID объект |  |
| `backup_file_url` | varchar |  | Резерв. ссылка |  |

<a id="patch_out"></a>
#### `patch_out` — Сформированные патчи

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | U |
| `dscr` | text |  | Описание патча |  |
| `file_code` | varchar |  | Код файла |  |
| `file_filename` | varchar |  | Имя файла |  |
| `file_id` | reference | [`files`](#files) | Файл |  |
| `row_color` | varchar |  | Цвет |  |
| `title` | varchar |  | Наименование |  |
| `remote_cis_id` | reference | [`remote_cis`](#remote_cis) | remote cis |  |

**Табличные части:** `patch_out_obj` → `patch_out_obj`.`patch_out_id` (Объекты)

**На неё ссылаются:** `patch_out_gitlab.patch_out_id`, `patch_out_obj.patch_out_id`

<a id="patch_out_gitlab"></a>
#### `patch_out_gitlab` — Выгрузки патчей в GitLab

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `patch_out_id` | reference | [`patch_out`](#patch_out) | Патч |  |
| `run_id` | varchar |  | Запуск |  |
| `stage` | varchar |  | Этап |  |
| `status` | varchar |  | Статус |  |
| `ref` | varchar |  | Ветка |  |
| `sha` | varchar |  | Коммит |  |
| `pipeline_id` | varchar |  | Pipeline |  |
| `web_url` | varchar |  | Ссылка |  |
| `info` | text |  | Подробности |  |

<a id="patch_out_obj"></a>
#### `patch_out_obj` — Объекты сформированного патча

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Code | UO |
| `entity_id` | reference | [`entities`](#entities) | Сущность | R |
| `id_object` | integer |  | ID объекта (PK) |  |
| `object_code` | varchar |  | Код объекта |  |
| `patch_out_id` | reference | [`patch_out`](#patch_out) | Сформированный патч | R |
| `title` | varchar |  | Наименование |  |
| `nn` | integer |  | Порядок |  |

<a id="persons"></a>
#### `persons` — Физические лица

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `name1` | varchar |  | Фамилия | R |
| `name2` | varchar |  | Имя | R |
| `name3` | varchar |  | Отчество |  |
| `iin` | varchar |  | ИИН | U |
| `is_ip` | boolean |  | ИП |  |
| `bday` | date |  | Дата рождения |  |
| `is_kh` | boolean |  | КХ |  |

**Табличные части:** `persons_cert` → `persons_cert`.`persons_id` (Сертификаты); `persons_edu_type` → `persons_edu_type`.`persons_id` (Образование); `persons_idcard` → `persons_idcard`.`persons_id` (Документы, удостоверяющие личности); `persons_marriage` → `persons_marriage`.`persons_id` (Свидетельство о заключения брака); `persons_gr` → `persons_gr`.`persons_id` (Гражданство)

**На неё ссылаются:** `persons_cert.persons_id`, `persons_edu_type.persons_id`, `persons_gr.persons_id`, `persons_idcard.persons_id`, `persons_marriage.persons_id`, `users.person_id`

<a id="persons_cert"></a>
#### `persons_cert` — Сертификаты

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `persons_id` | reference | [`persons`](#persons) | Физические лица | R |
| `its_r_person_cert_type_id` | reference | `its_r_person_cert_type` | Вид сертификата | R |
| `date_reg` | date |  | Дата регистрации |  |
| `file_id` | reference | [`files`](#files) | Файл с сертификатом | R |
| `its_r_person_edu_prog_lang_id` | reference | `its_r_person_edu_prog_lang` | Язык программирования |  |
| `docnum` | varchar |  | Номер сертификата |  |

<a id="persons_edu_type"></a>
#### `persons_edu_type` — Образование

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `persons_id` | reference | [`persons`](#persons) | Физические лица |  |
| `its_r_person_edu_type_id` | reference | `its_r_person_edu_type` | Вид образования | R |
| `file_id` | reference | [`files`](#files) | Скан Диплома | R |

<a id="persons_gr"></a>
#### `persons_gr` — Гражданство (old)

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `persons_id` | reference | [`persons`](#persons) | Физические лица |  |
| `not_osms` | boolean |  | Не подлежит социальному медицинскому страхованию | R |
| `date_start` | date |  | Дата начала | R |
| `date_end` | date |  | Дата окончания |  |

<a id="persons_idcard"></a>
#### `persons_idcard` — Документы, удостоверяющие личности

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `persons_id` | reference | [`persons`](#persons) | Физические лица |  |
| `its_r_idcard_type_id` | reference | `its_r_idcard_type` | Вид документа | R |
| `file1_id` | reference | [`files`](#files) | Основной скан | R |
| `file2_id` | reference | [`files`](#files) | Доп. скан |  |

<a id="persons_marriage"></a>
#### `persons_marriage` — Свидетельство о заключения брака

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `persons_id` | reference | [`persons`](#persons) | Физические лица |  |
| `file_id` | reference | [`files`](#files) | Свидетельство о заключении брака | R |
| `date_reg` | date |  | Дата заключения брака | R |

<a id="pods"></a>
#### `pods` — pods

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `hostname` | varchar |  |  |  |
| `port` | integer |  |  |  |
| `role_cron` | boolean |  |  |  |
| `role_kafka_reader` | boolean |  |  |  |
| `batch_worker_nn` | integer |  | Номер обработчика batch |  |
| `host` | varchar |  | Host |  |

<a id="portfolio"></a>
#### `portfolio` — Портфель проектов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**Табличные части:** `portfolio_user` → `portfolio_user`.`portfolio_id` (Участники); `portfolio_projects` → `projects`.`portfolio_id` (Проекты)

**На неё ссылаются:** `portfolio_user.portfolio_id`, `projects.portfolio_id`

<a id="portfolio_user"></a>
#### `portfolio_user` — Участники

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `portfolio_id` | reference | [`portfolio`](#portfolio) | Портфель проектов |  |
| `user_id` | reference | [`users`](#users) | Участник | R |

<a id="project_status"></a>
#### `project_status` — Статусы проектов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `projects.status_id`

<a id="projects"></a>
#### `projects` — Проекты

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `code_1c` | varchar |  | Код 1С |  |
| `is_delete` | boolean |  | Пометка удаления |  |
| `idx` | varchar |  | Индекс для нумерации |  |
| `is_folder` | boolean |  | Папка |  |
| `address` | varchar |  | Адрес |  |
| `description` | varchar |  | Описания |  |
| `portfolio_id` | reference | [`portfolio`](#portfolio) | Портфель |  |
| `row_color` | varchar |  | Цвет проекта |  |
| `its_cli_id` | reference | `its_cli` | Клиент |  |
| `open_tasks` | integer |  | Открытых задач | F |
| `status_id` | reference | [`project_status`](#project_status) | Статус | R |

**Табличные части:** `projects_workspace` → `projects_workspace`.`projects_id` (Доски); `projects_user` → `projects_user`.`projects_id` (Участники)

**На неё ссылаются:** `emp_gph.project_id`, `its_d_hr_termination.project_id`, `projects_user.projects_id`, `projects_workspace.projects_id`, `tasks.project_id`, `users.project_id`, `users_companies.project_id`, `users_project.project_id`

<a id="projects_user"></a>
#### `projects_user` — Участники

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `projects_id` | reference | [`projects`](#projects) | Проекты |  |
| `user_id` | reference | [`users`](#users) | Участник | R |

<a id="projects_workspace"></a>
#### `projects_workspace` — Доски

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `projects_id` | reference | [`projects`](#projects) | Проекты |  |
| `title` | varchar |  | Наименование | R |
| `dscr` | longtext |  | Описание |  |
| `can_comment` | reference | [`projects_workspace_vl`](#projects_workspace_vl) | Может комментировать |  |
| `can_add_user` | reference | [`projects_workspace_vl`](#projects_workspace_vl) | Может добавлять и удалять участников |  |
| `changing_on` | boolean |  | Изменение рабочего пространства |  |
| `wallpaper_on` | boolean |  | Обложки |  |
| `is_closed` | boolean |  | Закрыта |  |
| `subscribers` | jsonb |  | Подписанты |  |
| `wallpaper` | jsonb |  | Задний фон |  |
| `is_private` | boolean |  | Приватная |  |

**Табличные части:** `projects_workspace_tstatus` → `projects_workspace_tstatus`.`projects_workspace_id` (Статусы задач на доске); `projects_workspace_mark` → `projects_workspace_mark`.`projects_workspace_id` (Метки); `projects_workspace_users` → `projects_workspace_users`.`projects_workspace_id` (Участники)

**На неё ссылаются:** `projects_workspace_mark.projects_workspace_id`, `projects_workspace_tstatus.projects_workspace_id`, `projects_workspace_users.projects_workspace_id`, `tasks.workspace_id`

<a id="projects_workspace_mark"></a>
#### `projects_workspace_mark` — Метки

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `projects_workspace_id` | reference | [`projects_workspace`](#projects_workspace) | Доски |  |
| `color` | varchar |  | Цвет |  |
| `title` | varchar |  | Наименование |  |

<a id="projects_workspace_tstatus"></a>
#### `projects_workspace_tstatus` — Статусы задач на доске

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `projects_workspace_id` | reference | [`projects_workspace`](#projects_workspace) | Доски |  |
| `status_id` | reference | [`task_statuses`](#task_statuses) | Статус |  |
| `nn` | integer |  | Порядок |  |
| `subscribers` | jsonb |  | Подписаны |  |
| `title` | varchar |  | Наименование |  |
| `is_archive` | boolean |  | Архив |  |

**На неё ссылаются:** `tasks.workspace_s_id`

<a id="projects_workspace_use_type"></a>
#### `projects_workspace_use_type` — Тип участника

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `projects_workspace_users.type_id`

<a id="projects_workspace_users"></a>
#### `projects_workspace_users` — Участники

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `projects_workspace_id` | reference | [`projects_workspace`](#projects_workspace) | Доски |  |
| `type_id` | reference | [`projects_workspace_use_type`](#projects_workspace_use_type) | Тип | R |
| `user_id` | reference | [`users`](#users) | Пользователь | R |

<a id="projects_workspace_vl"></a>
#### `projects_workspace_vl` — Ограничения видимости досок

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `projects_workspace.can_add_user`, `projects_workspace.can_comment`

<a id="public_pages"></a>
#### `public_pages` — Публичные страницы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `page_id` | reference | [`pages`](#pages) | Страница |  |

<a id="qol_docs_ext_accounts"></a>
#### `qol_docs_ext_accounts` — Корреспонденты

*модуль `core`; тип `qol_doc_tp`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `account_id` | reference | [`accounts`](#accounts) | Корреспондент |  |

<a id="queries"></a>
#### `queries` — Запрос

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_id` | reference | [`entities`](#entities) | Entity | RO |
| `warning_text` | longtext |  | Текст предупреждения |  |
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `sql_text` | text |  | SQL запрос | R |
| `is_public` | boolean |  | Публично |  |
| `extdb_id` | reference | [`extdbs`](#extdbs) | Внешняя БД |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |
| `is_auto` | boolean |  | Автогенерация |  |
| `need_filter` | boolean |  | Нужен фильтр |  |
| `is_valid` | boolean |  | Валидирован |  |
| `no_check_grant` | boolean |  | Не проверять доступ на список |  |
| `params_count` | integer |  | количество параметров | F |

**На неё ссылаются:** `entities.def_sel_query_id`, `filter_set_cols.def_query_id`, `filter_set_dtls.query_id`, `pages.query_id`, `report_queries.query_id`, `ui_code_param.select_query_id`

<a id="read_rows"></a>
#### `read_rows` — Прочитанные строки

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_pk` | varchar |  | Entity PK |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `read_at` | timestamp |  | Дата прочтения |  |
| `title` | varchar |  | Наименование |  |

<a id="recent_rows"></a>
#### `recent_rows` — Недавние документы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `table_name` | varchar |  | Имя таблицы |  |
| `last_updated` | timestamp |  | Последнее обновление |  |
| `last_viewed` | timestamp |  | Последний просмотр |  |
| `update_quantity` | integer |  | Количество обновлений |  |
| `view_quantity` | integer |  | Количество добавлений |  |
| `pk` | integer |  | Первичный ключ (ID) |  |
| `title` | varchar |  | Заголовок |  |

<a id="regions"></a>
#### `regions` — Регионы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `cities.region_id`

<a id="release_notes"></a>
#### `release_notes` — Релиз ноутс

*модуль `core`; тип `document`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `dscr` | longtext |  | Описание |  |
| `release_at` | timestamp |  | Дата релиза |  |

<a id="remote_cis"></a>
#### `remote_cis` — Удаленные CI

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `uri` | varchar |  | URI |  |
| `access_token` | varchar |  | Токен доступа |  |
| `local_hostname` | varchar |  | Локальный Hostname |  |
| `local_port` | integer |  | Локальный порт |  |
| `mcp_auto_patchout` | boolean |  | Автоматически формировать патч MCP |  |

**На неё ссылаются:** `crontab.remote_cis_id`, `patch_out.remote_cis_id`

<a id="report_attrs"></a>
#### `report_attrs` — Атрибуты в отчете

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `report_entity_id` | reference | [`report_entities`](#report_entities) | Ссылка на привязанную сущность | O |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `obj` | varchar |  |  | O |
| `nn` | integer |  | Порядок |  |
| `show_filter` | boolean |  | Показать фильтр |  |

**На неё ссылаются:** `report_params.attr_id`

<a id="report_cond_types"></a>
#### `report_cond_types` — Виды условий в отчетах

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `report_params.cond_type_id`

<a id="report_entities"></a>
#### `report_entities` — Выбранные сущности в отчете

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `report_id` | reference | [`reports`](#reports) | Report | O |
| `entity_id` | reference | [`entities`](#entities) | Entity | O |

**Табличные части:** `report_attrs` → `report_attrs`.`report_entity_id` (Атрибуты отчетов)

**На неё ссылаются:** `report_attrs.report_entity_id`, `report_group_attrs.report_entity_id`, `report_summ_attrs.report_entity_id`

<a id="report_exp_tpls"></a>
#### `report_exp_tpls` — Шаблоны экспорта отчета

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `exp_tmp_ftype_id` | reference | [`exp_tmp_ftypes`](#exp_tmp_ftypes) | Тип файла |  |
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование |  |
| `template` | longtext |  | Шаблон |  |
| `report_id` | reference | [`reports`](#reports) | Отчет | O |
| `is_auto` | boolean |  | Автоматически создан |  |
| `is_active` | boolean |  | Активен |  |

<a id="report_group_attrs"></a>
#### `report_group_attrs` — Группируемые поля

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `report_id` | reference | [`reports`](#reports) | Отчет |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `report_entity_id` | reference | [`report_entities`](#report_entities) | Report Entity |  |

<a id="report_page"></a>
#### `report_page` — Страницы отчётов

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование | R |
| `page_id` | reference | [`pages`](#pages) | Страница | R |
| `grp` | varchar |  | Группа |  |
| `dscr` | text |  | Описание |  |
| `icon` | varchar |  | Иконка |  |
| `nn` | integer |  | Порядок |  |
| `is_featured` | boolean |  | В блоке «С чего начать» |  |

**Табличные части:** `report_page_role` → `report_page_role`.`report_page_id` (Роли доступа)

**На неё ссылаются:** `report_page_role.report_page_id`

<a id="report_page_role"></a>
#### `report_page_role` — Роли страницы отчёта

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `report_page_id` | reference | [`report_page`](#report_page) | Страница отчёта | R |
| `role_id` | reference | [`roles`](#roles) | Роль | R |
| `code` | varchar |  | Код | UO |

<a id="report_params"></a>
#### `report_params` — Параметры отчета

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `report_id` | reference | [`reports`](#reports) | Отчет | RO |
| `nn` | integer |  | Порядок |  |
| `attr_id` | reference | [`report_attrs`](#report_attrs) | Атрибут |  |
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `cond_type_id` | reference | [`report_cond_types`](#report_cond_types) | Вид сравнения |  |
| `ui_comp_id` | reference | [`ui_components`](#ui_components) | Компонент |  |
| `ui_width` | reference | [`ui_widths`](#ui_widths) | Ширина |  |

**Табличные части:** `report_params_cpv` → `report_params_cpv`.`report_params_id` (Параметры компонента)

**На неё ссылаются:** `report_params_cpv.report_params_id`

<a id="report_params_cpv"></a>
#### `report_params_cpv` — Параметры компонента

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `report_params_id` | reference | [`report_params`](#report_params) | Параметры отчета |  |
| `param_id` | reference | [`ui_comp_params`](#ui_comp_params) | Параметр | R |
| `value` | varchar |  | Значение | R |

<a id="report_queries"></a>
#### `report_queries` — Запросы отчетов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `report_id` | reference | [`reports`](#reports) | Report | RO |
| `query_id` | reference | [`queries`](#queries) | Запрос |  |

<a id="report_summ_attrs"></a>
#### `report_summ_attrs` — report_summ_attrs

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `report_id` | reference | [`reports`](#reports) | Report |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `func_id` | reference | [`report_summ_funcs`](#report_summ_funcs) | Суммир. функция |  |
| `report_entity_id` | reference | [`report_entities`](#report_entities) | Report Entity |  |

<a id="report_summ_funcs"></a>
#### `report_summ_funcs` — Суммирующие функции

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `func` | varchar |  | Функция |  |

**На неё ссылаются:** `report_summ_attrs.func_id`, `reports_pivotcol.summ_func_id`

<a id="report_tabs"></a>
#### `report_tabs` — Report Tab

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `reports.tab_id`

<a id="report_types"></a>
#### `report_types` — Типы отчетов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `process_id` | reference | [`bp_processes`](#bp_processes) | Бизнес процесс |  |
| `page_template` | longtext |  | Шаблон страницы |  |
| `angular_class` | longtext |  | Angular Class |  |
| `angular_template` | longtext |  | Angular Template |  |

**На неё ссылаются:** `reports.type_id`

<a id="reports"></a>
#### `reports` — Reports

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `type_id` | reference | [`report_types`](#report_types) | Тип отчета | R |
| `module_id` | reference | [`modules`](#modules) | Модуль | R |
| `menu_id` | reference | [`menus`](#menus) | Разместить в меню |  |
| `code` | varchar |  | Код | RUO |
| `page_id` | reference | [`pages`](#pages) | Страница |  |
| `entity_id` | reference | [`entities`](#entities) | Главная сущность |  |
| `pivot_hide_total` | boolean |  | Скрыть итого |  |
| `pivot_title` | varchar |  | Pivot Title |  |
| `tab_nn` | integer |  | Номер вкладки |  |
| `tab_id` | reference | [`report_tabs`](#report_tabs) | Вкладка |  |

**Табличные части:** `report_params` → `report_params`.`report_id` (Параметры); `report_entities` → `report_entities`.`report_id` (Сущности отчетов); `report_queries` → `report_queries`.`report_id` (Запросы отчетов); `report_exp_tpls` → `report_exp_tpls`.`report_id` (Шаблоны экспорта); `reports_chart` → `reports_chart`.`reports_id` (Графики); `reports_pivotcol` → `reports_pivotcol`.`reports_id` (Колонки Pivot)

**На неё ссылаются:** `report_entities.report_id`, `report_exp_tpls.report_id`, `report_group_attrs.report_id`, `report_params.report_id`, `report_queries.report_id`, `report_summ_attrs.report_id`, `reports_chart.reports_id`, `reports_pivotcol.reports_id`

<a id="reports_chart"></a>
#### `reports_chart` — Графики

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `reports_id` | reference | [`reports`](#reports) | Reports |  |
| `ui_chart_id` | reference | [`ui_chart`](#ui_chart) | График | R |
| `data_field` | varchar |  | Поле для данных | R |
| `label_field` | varchar |  | Поле для значения | R |
| `color_field` | varchar |  | Поле для цвета |  |
| `nn` | integer |  | Порядок |  |

<a id="reports_pivotcol"></a>
#### `reports_pivotcol` — Колонки Pivot

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `reports_id` | reference | [`reports`](#reports) | Reports |  |
| `title` | varchar |  | Наименование колонки | R |
| `summ_func_id` | reference | [`report_summ_funcs`](#report_summ_funcs) | Агрегирирующая функция | R |
| `col` | varchar |  | Поле | R |
| `nn` | integer |  | Порядок |  |
| `before_x` | boolean |  | Перед периодом |  |

<a id="reserved_word"></a>
#### `reserved_word` — Зарезервированные слова

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

<a id="rest_content_types"></a>
#### `rest_content_types` — rest_content_types

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `mime` | varchar |  | Mime |  |

**На неё ссылаются:** `rest_services.res_content_type_id`

<a id="rest_services"></a>
#### `rest_services` — rest_services

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `warning_text` | longtext |  | Текст предупреждения |  |
| `module_id` | reference | [`modules`](#modules) | Модуль | R |
| `custom_id` | reference | [`customs`](#customs) | Кастомизация |  |
| `test_input` | longtext |  | Тестовые входные данные |  |
| `test_output` | longtext |  | Тестовые выходные данные |  |
| `is_public` | boolean |  | Публичный доступ |  |
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `dscr` | varchar |  | Описание |  |
| `body` | longtext |  | Скрипт | R |
| `is_redirect_output` | boolean |  | Редирект на output |  |
| `cut_status_info` | boolean |  | Сокращенный ответ |  |
| `res_content_type_id` | reference | [`rest_content_types`](#rest_content_types) | Response Content-Type |  |
| `only_auth` | boolean |  | Только авториз. пользователи |  |
| `is_valid` | boolean |  | Валидный |  |
| `no_parallel` | boolean |  | Запрет параллельного запуска |  |
| `run_url` | varchar |  | Run URL | F |
| `mcp` | boolean |  | Поддержка MCP |  |

**Табличные части:** `role_rest_services` → `role_rest_services`.`rest_service_id` (Роли)

**На неё ссылаются:** `dirs.restservice_id`, `rest_srv_hdrs.service_id`, `role_rest_services.rest_service_id`

<a id="rest_srv_hdrs"></a>
#### `rest_srv_hdrs` — Заголовки Сервисов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `service_id` | reference | [`rest_services`](#rest_services) | Сервис |  |
| `header` | varchar |  | Заголовок |  |
| `value` | varchar |  | Значение |  |
| `m_options` | boolean |  | Метод OPTIONS |  |
| `m_post` | boolean |  | Метод POST |  |
| `m_get` | boolean |  | Метод GET |  |
| `m_put` | boolean |  | Метод PUT |  |
| `m_delete` | boolean |  | Метод DELETE |  |

<a id="restapi_tokens"></a>
#### `restapi_tokens` — restapi_tokens

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `is_active` | boolean |  | Активен |  |

<a id="role_menus"></a>
#### `role_menus` — Role Menus

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `role_id` | reference | [`roles`](#roles) | Роль | O |
| `menu_id` | reference | [`menus`](#menus) | Меню | O |
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |

<a id="role_pages"></a>
#### `role_pages` — Параметры ролей

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `page_id` | reference | [`pages`](#pages) | Страница |  |
| `role_id` | reference | [`roles`](#roles) | Role |  |

<a id="role_params"></a>
#### `role_params` — Role params

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `role_id` | reference | [`roles`](#roles) | Role |  |
| `param_id` | reference | [`params`](#params) | Параметр |  |
| `value` | varchar |  | Значение |  |

<a id="role_queries"></a>
#### `role_queries` — Запросы ролей

*модуль `core`; тип `table`*

_Прикладных полей нет (только системные)._

<a id="role_rest_services"></a>
#### `role_rest_services` — Role Rest Services

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `role_id` | reference | [`roles`](#roles) | Role | O |
| `rest_service_id` | reference | [`rest_services`](#rest_services) | Rest Service | O |

<a id="roles"></a>
#### `roles` — Роли

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `home_page_id` | reference | [`pages`](#pages) | Домашняя страница |  |
| `module_id` | reference | [`modules`](#modules) | Модуль | R |
| `is_active` | boolean |  | Активна |  |
| `dscr` | longtext |  | Краткое описание роли |  |
| `default_dashboard_id` | reference | [`dashboards`](#dashboards) | Рабочий стол по умолчанию |  |
| `custom_id` | reference | [`customs`](#customs) | Custom Id |  |
| `login_by_eds` | boolean |  | Вход по ЭЦП |  |
| `login_by_password` | boolean |  | Вход по логин и пароль |  |
| `its_req_wf_id` | reference | `its_req_wf` | Workflow по заявкам |  |

**Табличные части:** `entity_grants` → `entity_grants`.`role_id` (Доступы); `roles_canassign` → `roles_canassign`.`roles_id` (Может назначать роли)

**На неё ссылаются:** `angular_menu_role.role_id`, `bp_actors.role_id`, `bp_points.actor_role_id`, `bp_points.role_id`, `bp_points.usertask_role_id`, `bp_process_roles.role_id`, `companies_cat_role.role_id`, `dashboards_ava_page_role.role_id`, `dashboards_page_exrole.role_id`, `dashboards_page_role.role_id`, `entity_grants.role_id`, `ldap_group_roles.role_id`, `mcp_instruction_role.role_id`, `mcp_method_role.role_id`, `modules.role_id`, `page_menu_role.role_id`, `report_page_role.role_id`, `role_menus.role_id`, `role_pages.role_id`, `role_params.role_id`, `role_rest_services.role_id`, `roles_canassign.role_id`, `roles_canassign.roles_id`, `task_approve_t_s.role_id`, `task_approve_t_s_roles.role_id`, `tasks.role_id`, `ui_quick_action_role.role_id`, `user_roles.role_id`

<a id="roles_canassign"></a>
#### `roles_canassign` — Может назначать роли

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `roles_id` | reference | [`roles`](#roles) | Роли |  |
| `role_id` | reference | [`roles`](#roles) | Роль | R |

<a id="s3bucket"></a>
#### `s3bucket` — S3 Bucket

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `access_key_id` | varchar |  | Access Key Id |  |
| `secret_access_key` | varchar |  | Secret Access Key |  |
| `endpoint` | varchar |  | Endpoint |  |
| `bucket` | varchar |  | Bucket |  |
| `usessl` | boolean |  | Use SSL |  |

**На неё ссылаются:** `dirs.s3bucket_id`, `files.s3bucket_id`

<a id="session_var"></a>
#### `session_var` — Переменные сессий

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `session` | varchar |  | Сессия |  |
| `var_code` | varchar |  | Код переменной |  |
| `var_value` | varchar |  | Значение переменной |  |

<a id="sex"></a>
#### `sex` — Пол

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `users.sex_fl`

<a id="sla"></a>
#### `sla` — SLA

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `workflow_id` | reference | [`sla_workflow`](#sla_workflow) | Workflow |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование | R |
| `hr` | double |  | Часы |  |
| `mn` | double |  | Минуты |  |
| `sc` | double |  | Секунды |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность | R |
| `is_active` | boolean |  | Активен |  |

**Табличные части:** `sla_cnd_start` → `sla_cnd_start`.`sla_id` (Условие для старта); `sla_cnd_pause` → `sla_cnd_pause`.`sla_id` (Условие для паузы); `sla_cnd_stop` → `sla_cnd_stop`.`sla_id` (Условие для остановки); `sla_cnd_reset` → `sla_cnd_reset`.`sla_id` (Условие для сброса)

**На неё ссылаются:** `sla_cnd_pause.sla_id`, `sla_cnd_reset.sla_id`, `sla_cnd_start.sla_id`, `sla_cnd_stop.sla_id`, `sla_pk.sla_id`

<a id="sla_cnd_pause"></a>
#### `sla_cnd_pause` — Условие для паузы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sla_id` | reference | [`sla`](#sla) | SLA |  |
| `entity_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `func_id` | reference | [`filter_funcs`](#filter_funcs) | Оператор |  |
| `value` | longtext |  | Значение |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность | F |

**Табличные части:** `sla_cnd_pause_value` → `sla_cnd_pause_value`.`sla_cnd_pause_id` (Значения)

**На неё ссылаются:** `sla_cnd_pause_value.sla_cnd_pause_id`

<a id="sla_cnd_pause_value"></a>
#### `sla_cnd_pause_value` — Значения

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sla_cnd_pause_id` | reference | [`sla_cnd_pause`](#sla_cnd_pause) | Условие для паузы |  |
| `value` | longtext |  | Значение |  |

<a id="sla_cnd_reset"></a>
#### `sla_cnd_reset` — Условие для сброса

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sla_id` | reference | [`sla`](#sla) | SLA |  |
| `entity_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `func_id` | reference | [`filter_funcs`](#filter_funcs) | Оператор |  |
| `value` | longtext |  | Значение |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность | F |

**Табличные части:** `sla_cnd_reset_value` → `sla_cnd_reset_value`.`sla_cnd_reset_id` (Значения)

**На неё ссылаются:** `sla_cnd_reset_value.sla_cnd_reset_id`

<a id="sla_cnd_reset_value"></a>
#### `sla_cnd_reset_value` — Значения

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sla_cnd_reset_id` | reference | [`sla_cnd_reset`](#sla_cnd_reset) | Условие для сброса |  |
| `value` | longtext |  | Значение |  |

<a id="sla_cnd_start"></a>
#### `sla_cnd_start` — Условие для старта

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sla_id` | reference | [`sla`](#sla) | SLA |  |
| `entity_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `func_id` | reference | [`filter_funcs`](#filter_funcs) | Оператор |  |
| `value` | longtext |  | Значение |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность | F |

**Табличные части:** `sla_cnd_start_value` → `sla_cnd_start_value`.`sla_cnd_start_id` (Значения)

**На неё ссылаются:** `sla_cnd_start_value.sla_cnd_start_id`

<a id="sla_cnd_start_value"></a>
#### `sla_cnd_start_value` — Значения

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sla_cnd_start_id` | reference | [`sla_cnd_start`](#sla_cnd_start) | Условие для старта |  |
| `value` | longtext |  | Значение |  |

<a id="sla_cnd_stop"></a>
#### `sla_cnd_stop` — Условие для остановки

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sla_id` | reference | [`sla`](#sla) | SLA | R |
| `entity_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут | R |
| `func_id` | reference | [`filter_funcs`](#filter_funcs) | Оператор | R |
| `value` | longtext |  | Значение | R |
| `entity_id` | reference | [`entities`](#entities) | Сущность | F |

**Табличные части:** `sla_cnd_stop_value` → `sla_cnd_stop_value`.`sla_cnd_stop_id` (Значения)

**На неё ссылаются:** `sla_cnd_stop_value.sla_cnd_stop_id`

<a id="sla_cnd_stop_value"></a>
#### `sla_cnd_stop_value` — Значения

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sla_cnd_stop_id` | reference | [`sla_cnd_stop`](#sla_cnd_stop) | Условие для остановки |  |
| `value` | longtext |  | Значение |  |

<a id="sla_pk"></a>
#### `sla_pk` — SLA экземпляр

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `pk` | integer |  | Первичный Ключ |  |
| `last_start` | timestamp |  | Последний старт |  |
| `last_stop` | timestamp |  | Последняя остановка |  |
| `last_pause` | timestamp |  | Последняя пауза |  |
| `last_reset` | timestamp |  | Последний сброс |  |
| `start_value` | integer |  | Время работы |  |
| `pause_value` | integer |  | Время паузы |  |
| `sla_id` | reference | [`sla`](#sla) | SLA |  |
| `started` | boolean |  | Запущен |  |

**На неё ссылаются:** `sla_task.pk_id`

<a id="sla_source_type"></a>
#### `sla_source_type` — Источники SLA

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

<a id="sla_task"></a>
#### `sla_task` — Задачи SLA

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `pk_id` | reference | [`sla_pk`](#sla_pk) | Экземпляр |  |
| `workflow_id` | reference | [`sla_workflow`](#sla_workflow) | Workflow |  |

<a id="sla_workflow"></a>
#### `sla_workflow` — SLA Workflow

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**Табличные части:** `sla_workflow_bp` → `sla_workflow_bp`.`sla_workflow_id` (Запускаемые в SLA Бизнес-процессы)

**На неё ссылаются:** `sla.workflow_id`, `sla_task.workflow_id`, `sla_workflow_bp.sla_workflow_id`

<a id="sla_workflow_bp"></a>
#### `sla_workflow_bp` — Запускаемые в SLA Бизнес-процессы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sla_workflow_id` | reference | [`sla_workflow`](#sla_workflow) | SLA Workflow |  |
| `bp_process_id` | reference | [`bp_processes`](#bp_processes) | Бизнес-процесс |  |

<a id="soap"></a>
#### `soap` — Soap Сервисы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `by_script` | boolean |  | Обработка скриптом |  |
| `title` | varchar |  | Наименование | R |
| `wsdl_url` | varchar |  | WSDL url | F |
| `script` | longtext |  | Скрипт | R |
| `wsdl` | longtext |  | WSDL |  |

**Табличные части:** `soap_m` → `soap_m`.`soap_id` (Методы); `soap_xsd` → `soap_xsd`.`soap_id` (XSD)

**На неё ссылаются:** `soap_m.soap_id`, `soap_xsd.soap_id`

<a id="soap_m"></a>
#### `soap_m` — Методы Soap

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `soap_id` | reference | [`soap`](#soap) | SOAP |  |
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |

**Табличные части:** `soap_mp` (без сущности) (Параметры (битая ТЧ: связанная сущность не задана))

<a id="soap_xsd"></a>
#### `soap_xsd` — SOAP XSD

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `soap_id` | reference | [`soap`](#soap) | SOAP |  |
| `xsd` | longtext |  | XSD |  |

<a id="staff_position"></a>
#### `staff_position` — Штатная должность

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `company_id` | reference | [`companies`](#companies) | Организация |  |
| `deps_id` | reference | [`deps`](#deps) | Подразделение |  |
| `is_delete` | boolean |  | Пометка удаления |  |
| `hr_position_id` | reference | [`hr_position`](#hr_position) | HR Position |  |
| `title_en` | varchar |  | Наименование на английском |  |
| `title_vp` | varchar |  | Наименование в винительном падеже |  |
| `long_title` | varchar |  | Длинное наименование |  |
| `title_tp` | varchar |  | Наименование в творительном падеже |  |
| `title_dp` | varchar |  | Наименование в дательном падеже |  |
| `title_rp` | varchar |  | Наименование в родительном падеже |  |
| `title_kk` | varchar |  | Наименование на казахском |  |

**На неё ссылаются:** `its_d_hr_termination.staff_position_id`, `task_staff.staff_position_id`, `users_companies.staff_position_id`

<a id="staff_type"></a>
#### `staff_type` — Тип персонала

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `users_companies.staff_type_id`

<a id="strenge_passwords"></a>
#### `strenge_passwords` — Надежность паролей

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `reg_value` | varchar |  | Значение регистрации |  |

<a id="struct_fields"></a>
#### `struct_fields` — Поля структур

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `struct_id` | reference | [`structs`](#structs) | Структура |  |
| `parent_id` | reference | [`struct_fields`](#struct_fields) | Родитель |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `rq` | boolean |  | Обязательно |  |
| `enitity_link_id` | reference | [`entities`](#entities) | Entity Link |  |

**На неё ссылаются:** `struct_fields.parent_id`

<a id="structs"></a>
#### `structs` — Structs

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | U |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `struct_fields.struct_id`

<a id="table_log_dtls"></a>
#### `table_log_dtls` — Детализация аудита

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `col` | varchar |  | Col |  |
| `val` | longtext |  | Значение |  |
| `log_id` | reference | [`table_logs`](#table_logs) | Лог |  |
| `oldval` | longtext |  | Старое значение |  |

<a id="table_logs"></a>
#### `table_logs` — Аудит

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `table_name` | varchar |  | Имя таблицы |  |
| `action` | varchar |  | Действие |  |
| `user_id` | integer |  | Пользователь |  |
| `pk` | integer |  |  |  |
| `extime` | timestamp |  |  |  |
| `version` | varchar |  | Version |  |
| `sess` | varchar |  | Сессия |  |

**На неё ссылаются:** `table_log_dtls.log_id`

<a id="table_part_cols"></a>
#### `table_part_cols` — Колонки в табличной части

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `table_part_id` | reference | [`table_parts`](#table_parts) | Табличная часть | RO |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут | RO |
| `ui_comp_id` | reference | [`ui_components`](#ui_components) | Компонент |  |
| `ui_ng_if` | longtext |  | Angular if |  |
| `nn` | integer |  | Порядок |  |
| `ui_ng_readonly` | longtext |  | Выражение только чтение |  |
| `ui_width` | integer |  | Ширина |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность | F |
| `entity_link_id` | reference | [`entities`](#entities) | Связанная сущность | F |
| `sort_nn` | integer |  | Порядок сортировки |  |
| `rq_mark` | boolean |  | Отметка обязательности |  |
| `ui_ng_title` | longtext |  | Выражение для заголовка |  |

**Табличные части:** `table_part_cols_a` → `table_part_cols_a`.`table_part_cols_id` (Атрибуты в колонке табличной части)

**На неё ссылаются:** `table_part_cols_a.table_part_cols_id`

<a id="table_part_cols_a"></a>
#### `table_part_cols_a` — Атрибуты в колонке табличной части

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `table_part_cols_id` | reference | [`table_part_cols`](#table_part_cols) | Колонки в табличной части |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `ui_comp_id` | reference | [`ui_components`](#ui_components) | Компонент |  |
| `ui_ng_if` | longtext |  | Angular if |  |
| `ui_ng_readonly` | longtext |  | Выражение только чтение |  |
| `nn` | integer |  | Порядок |  |
| `tp_id` | reference | [`table_parts`](#table_parts) | Вывести табличную часть |  |
| `code` | varchar |  | Код | UO |
| `t_id` | reference | [`table_part_cols_a_t`](#table_part_cols_a_t) | Вид |  |
| `html` | longtext |  | HTML |  |
| `sort_nn` | integer |  | Порядок сортировки |  |
| `attr_autosave` | boolean |  | Автосохранение |  |

**Табличные части:** `table_part_cols_a_pv` → `table_part_cols_a_pv`.`table_part_cols_a_id` (Параметры атрибута в колонке табличной части)

**На неё ссылаются:** `table_part_cols_a_pv.table_part_cols_a_id`

<a id="table_part_cols_a_pv"></a>
#### `table_part_cols_a_pv` — Параметры атрибута в колонке табличной части

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `table_part_cols_a_id` | reference | [`table_part_cols_a`](#table_part_cols_a) | Атрибуты в колонке табличной части |  |
| `param_id` | reference | [`ui_comp_params`](#ui_comp_params) | Параметр | R |
| `value` | varchar |  | Значение | R |
| `code` | varchar |  | Код | UO |

<a id="table_part_cols_a_t"></a>
#### `table_part_cols_a_t` — Вид

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `table_part_cols_a.t_id`

<a id="table_part_param_values"></a>
#### `table_part_param_values` — Настройка параметров табличной части

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `value` | varchar |  | Значение |  |
| `param_id` | reference | [`table_part_params`](#table_part_params) | Параметр | O |
| `table_part_id` | reference | [`table_parts`](#table_parts) | Табличная часть | O |

<a id="table_part_params"></a>
#### `table_part_params` — Параметры табличных частей

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `pages_ui_blocks_n_tpv.param_id`, `table_part_param_values.param_id`

<a id="table_part_types"></a>
#### `table_part_types` — Виды табличных частей

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `ng_template` | longtext |  | AngularJs Шаблон |  |
| `ng_template3` | longtext |  | AngularJs Шаблон v3 |  |
| `angular_template` | longtext |  | Angular template | R |

**На неё ссылаются:** `table_parts.type_id`

<a id="table_parts"></a>
#### `table_parts` — Табличные части

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_id` | reference | [`entities`](#entities) | Сущность | RO |
| `code` | varchar |  | Код | RO |
| `title` | varchar |  | Наименование |  |
| `entity_link_id` | reference | [`entities`](#entities) | Связанная сущность | R |
| `link_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Связана по полю | R |
| `type_id` | reference | [`table_part_types`](#table_part_types) | Вид |  |
| `ng_if` | text |  | Angular if |  |
| `gen_show_cols` | boolean |  | Генерировать видимые колонки |  |
| `is_child_obj` | boolean |  | Дочерний объект |  |
| `nn` | integer |  |  |  |
| `rq_tb` | boolean |  | Не включать в проверку |  |
| `ui_block_id` | reference | [`entity_ui_blocks`](#entity_ui_blocks) | UI Блок |  |
| `tab_nn` | integer |  | Номер вкладки |  |
| `rq` | boolean |  | Обязательно к заполнению |  |
| `help_text` | longtext |  | Текст для помощи |  |
| `sort_expr` | longtext |  | Выражение сортировки |  |
| `th_style` | longtext |  | Стиль заголовка |  |
| `td_style` | longtext |  | Стиль ячейки |  |

**Табличные части:** `table_part_param` → `table_part_param_values`.`table_part_id` (Параметры); `table_part_cols` → `table_part_cols`.`table_part_id` (Колонки); `table_parts_tp` → `table_parts_tp`.`table_parts_id` (Вложенные табличные части)

**На неё ссылаются:** `entity_ui_blocks_n.tp_id`, `pages_ui_blocks_n.tp_id`, `table_part_cols.table_part_id`, `table_part_cols_a.tp_id`, `table_part_param_values.table_part_id`, `table_parts_cross.cross_table_part_id`, `table_parts_cross.table_part_id`, `table_parts_tp.table_parts_id`, `table_parts_tp.tp_id`

<a id="table_parts_cross"></a>
#### `table_parts_cross` — Кросс-табличные части

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `table_part_id` | reference | [`table_parts`](#table_parts) | Табличная часть |  |
| `cross_table_part_id` | reference | [`table_parts`](#table_parts) | Кросс табличная часть |  |

<a id="table_parts_tp"></a>
#### `table_parts_tp` — Вложенные табличные части

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `table_parts_id` | reference | [`table_parts`](#table_parts) | Табличные части |  |
| `tp_id` | reference | [`table_parts`](#table_parts) | Табличная часть | R |
| `nn` | integer |  | Порядок |  |
| `code` | varchar |  | Код вложенной табличной части | RUO |

<a id="task_approve_filluser"></a>
#### `task_approve_filluser` — Заполнить пользователя

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `task_approve_t_s.filluser_id`, `tasks.filluser_id`

<a id="task_approve_res"></a>
#### `task_approve_res` — Результат согласования

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование |  |
| `do_title` | varchar |  | Текст действия |  |
| `bp_process_id` | reference | [`bp_processes`](#bp_processes) | Бизнес-процесс |  |
| `button_class` | varchar |  | Class Кнопки |  |
| `row_color` | varchar |  | Цвет строки |  |
| `task_type_id` | reference | [`task_types`](#task_types) | Вид задачи |  |
| `rejected` | boolean |  | Отказано |  |
| `nn` | integer |  | Порядок |  |
| `close_text` | longtext |  | Текст оповещения о закрытии задачи |  |
| `do_hst_title` | varchar |  | Текст действия в прошедшем числе |  |

**На неё ссылаются:** `task_approve_t_s_c.res_id`, `tasks.approve_res2_id`, `tasks.approve_res_id`

<a id="task_approve_t"></a>
#### `task_approve_t` — Шаблоны согласований

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `user_id` | reference | [`users`](#users) | Владелец личного шаблона |  |
| `can_add_task` | boolean |  | Возможность добавления согласующих |  |
| `can_block` | boolean |  | Может блокировать почту |  |

**Табличные части:** `task_approve_t_s` → `task_approve_t_s`.`task_approve_t_id` (Этапы согласования)

**На неё ссылаются:** `entities.task_approve_t_id`, `task_approve_t_s.task_approve_t_id`

<a id="task_approve_t_event_type"></a>
#### `task_approve_t_event_type` — Виды событий

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `task_approve_t_s_event.event_type_id`

<a id="task_approve_t_s"></a>
#### `task_approve_t_s` — Этапы согласования

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `task_approve_t_id` | reference | [`task_approve_t`](#task_approve_t) | Шаблоны согласований | O |
| `step_nn` | integer |  | Номер шага | RO |
| `nn` | integer |  | Подпункт | RO |
| `user_id` | reference | [`users`](#users) | Согласующий |  |
| `title` | varchar |  | Описание согласования | R |
| `is_rq` | boolean |  | Обязательно |  |
| `can_change_user` | boolean |  | Изменение согласующего |  |
| `staff_id` | reference | [`task_staff`](#task_staff) | Формула |  |
| `has_custom` | boolean |  | Использовать собственные процессы |  |
| `type_id` | reference | [`task_types`](#task_types) | Вид задачи | R |
| `is_planned` | boolean |  | Запланировать задачу |  |
| `plan_d` | integer |  | Через дней |  |
| `plan_h` | integer |  | Через часов |  |
| `plan_m` | integer |  | Через минут |  |
| `can_add` | boolean |  | Можно добавлять |  |
| `hide_type_res` | boolean |  | Не показывать процессы по виду задач |  |
| `set_due` | boolean |  | Установить срок |  |
| `due_d` | integer |  | Срок в днях |  |
| `due_h` | integer |  | Срок в часах |  |
| `due_m` | integer |  | Срок в минутах |  |
| `recomm` | varchar |  | Рекоммендации по заполнению |  |
| `filluser_id` | reference | [`task_approve_filluser`](#task_approve_filluser) | Заполнить пользователем |  |
| `hide_from_initiator` | boolean |  | Скрывать задачу от инициатора |  |
| `use_ng_if` | boolean |  | Использовать условие для этапа |  |
| `ng_if` | longtext |  | Условие этапа |  |
| `noedit_due` | boolean |  | Запрет редактирования срока |  |
| `is_cus_assign_text` | boolean |  | Настроить текст уведомления о назначении задачи |  |
| `cus_assign_text` | longtext |  | Текст уведомления о назначении задачи |  |
| `cus_assign_subject` | longtext |  | Тема уведомления о назначении задачи |  |
| `use_365` | boolean |  | Использовать календарь 365 дней |  |
| `can_empty_user_id` | boolean |  | Можно не указывать пользователя |  |
| `role_id` | reference | [`roles`](#roles) | Роль |  |
| `can_change_nn` | boolean |  | Возможность изменения типа согласования |  |
| `disable_notify` | boolean |  | Отключить оповещение |  |
| `approve_type_id` | reference | [`task_approve_type`](#task_approve_type) | Тип согласования |  |
| `query_code` | varchar |  | Запрос для выборки (query_code) |  |
| `use_users_comps` | boolean |  | Использовать карточку сотрудника |  |
| `max_users` | integer |  | Максимальное количество пользователей |  |
| `rt_id` | reference | [`task_approve_t_s_rt`](#task_approve_t_s_rt) | Тип ответственного | R |
| `responsible_txt` | longtext |  | Ответственный | F |
| `dep_grp_type_id` | reference | [`dep_grp_type`](#dep_grp_type) | Вид группы подразделения |  |
| `only_one_user` | boolean |  | Добавить только одного |  |

**Табличные части:** `task_approve_t_s_c` → `task_approve_t_s_c`.`task_approve_t_s_id` (Собственные процессы); `task_approve_t_s_term` → `task_approve_t_s_term`.`task_approve_t_s_id` (Интервалы оповещения); `task_approve_t_s_roles` → `task_approve_t_s_roles`.`task_approve_t_s_id` (Роли); `task_approve_t_s_event` → `task_approve_t_s_event`.`task_approve_t_s_id` (События)

**На неё ссылаются:** `task_approve_t_s_c.task_approve_t_s_id`, `task_approve_t_s_event.task_approve_t_s_id`, `task_approve_t_s_roles.task_approve_t_s_id`, `task_approve_t_s_term.task_approve_t_s_id`, `tasks.approve_t_s_id`

<a id="task_approve_t_s_c"></a>
#### `task_approve_t_s_c` — Собственные процессы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `task_approve_t_s_id` | reference | [`task_approve_t_s`](#task_approve_t_s) | Этапы согласования | RO |
| `bp_process_id` | reference | [`bp_processes`](#bp_processes) | Процесс | R |
| `res_id` | reference | [`task_approve_res`](#task_approve_res) | Результат согласования | R |
| `nn` | integer |  | Порядок | RO |
| `do_title` | varchar |  | Текст кнопки |  |
| `cond_lua` | longtext |  | Условие запуска |  |
| `is_cond` | boolean |  | Условие запуска |  |
| `is_cus_close_text` | boolean |  | Настроить текст уведомления о завершении задачи |  |
| `cus_close_subject` | longtext |  | Тема уведомления о завершении задачи |  |
| `cus_close_text` | longtext |  | Текст уведомления о завершении задачи |  |
| `dontshow_children_open` | boolean |  | Не показывать, если есть дочерние открытые задачи |  |
| `deps_entities_counter` | boolean |  | Устанавливать номер по Счетчики по подразделению и документам |  |
| `its_r_nomen_docnum` | boolean |  | Устанавливать номер по индексу номенклатуры |  |

<a id="task_approve_t_s_event"></a>
#### `task_approve_t_s_event` — События

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `task_approve_t_s_id` | reference | [`task_approve_t_s`](#task_approve_t_s) | Этапы согласования |  |
| `event_type_id` | reference | [`task_approve_t_event_type`](#task_approve_t_event_type) | Событие | R |
| `bp_process_id` | reference | [`bp_processes`](#bp_processes) | Запуск бизнес-процесса | R |

<a id="task_approve_t_s_roles"></a>
#### `task_approve_t_s_roles` — Роли

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `task_approve_t_s_id` | reference | [`task_approve_t_s`](#task_approve_t_s) | Этапы согласования |  |
| `role_id` | reference | [`roles`](#roles) | Роль | R |
| `send_by_role` | boolean |  | Назначить этап по роли |  |

<a id="task_approve_t_s_rt"></a>
#### `task_approve_t_s_rt` — Вид ответственного

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `task_approve_t_s.rt_id`

<a id="task_approve_t_s_term"></a>
#### `task_approve_t_s_term` — Интервалы оповещения

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `task_approve_t_s_id` | reference | [`task_approve_t_s`](#task_approve_t_s) | Этапы согласования |  |
| `term_id` | reference | [`notify_term`](#notify_term) | Интервал |  |

<a id="task_approve_type"></a>
#### `task_approve_type` — Тип согласования

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `task_approve_t_s.approve_type_id`, `tasks.approve_type_id`

<a id="task_hst"></a>
#### `task_hst` — История по задачам

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_pk` | varchar |  | Entity PK |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `action_txt` | longtext |  | Действие |  |
| `txt` | longtext |  | Комментарии |  |
| `file_id` | reference | [`files`](#files) | Файл |  |
| `task_id` | reference | [`tasks`](#tasks) | ID задачи |  |
| `parent_id` | reference | [`task_hst`](#task_hst) | Родитель |  |
| `files` | jsonb |  | Файлы |  |
| `is_resolve` | boolean |  | Резолюция |  |

**На неё ссылаются:** `task_hst.parent_id`

<a id="task_prior"></a>
#### `task_prior` — Приоритет задачи

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `row_color` | varchar |  | Цвет строки |  |

**На неё ссылаются:** `tasks.prior_id`

<a id="task_repeat_times"></a>
#### `task_repeat_times` — Повторы и периоды для задачи

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `sql_interval_by` | varchar |  | Наименование в SQL Interval |  |
| `sql_interval_long` | integer |  | Число повторов по SQL Interval |  |

**На неё ссылаются:** `tasks.repeat_time_id`

<a id="task_staff"></a>
#### `task_staff` — Должностные лица

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `formula` | longtext |  | Формула |  |
| `company_id` | reference | [`companies`](#companies) | Организация |  |
| `staff_position_id` | reference | [`staff_position`](#staff_position) | Штатная должность |  |
| `users_companies_id` | reference | [`users_companies`](#users_companies) | Сотрудник |  |
| `job_title` | varchar |  | Наименование должности |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |

**На неё ссылаются:** `task_approve_t_s.staff_id`, `users_companies.task_staff_id`

<a id="task_statuses"></a>
#### `task_statuses` — Статусы задач

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `color` | varchar |  | Color |  |
| `button_color` | varchar |  | Цвет кнопки |  |
| `is_closed` | boolean |  | Закрытая задача |  |
| `entity_id` | reference | [`entities`](#entities) | Относится к сущности |  |
| `is_kanban` | boolean |  | Для канбана |  |
| `is_custom` | boolean |  | Пользовательский статус |  |

**На неё ссылаются:** `projects_workspace_tstatus.status_id`, `task_types.init_status_id`, `tasks.status2_id`, `tasks.status_id`

<a id="task_types"></a>
#### `task_types` — Виды задач

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `icon` | varchar |  | Icon |  |
| `color` | varchar |  | Color |  |
| `init_status_id` | reference | [`task_statuses`](#task_statuses) | Статус инициализации |  |
| `one_approve` | boolean |  | Достаточно одного согласования |  |

**На неё ссылаются:** `task_approve_res.task_type_id`, `task_approve_t_s.type_id`, `tasks.type_id`

<a id="tasks"></a>
#### `tasks` — tasks

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `manager_id` | reference | [`users`](#users) | Ответственный |  |
| `due_at` | timestamp |  | Срок |  |
| `link` | varchar |  | Link |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование | R |
| `dscr` | text |  | Описание |  |
| `remind_hour` | integer |  | Напомнить за час |  |
| `remind_minute` | integer |  | Напомнить за мин |  |
| `is_od_reminded` | boolean |  | Напомнил о просрочке |  |
| `is_reminded` | boolean |  | Напомнил |  |
| `read_at` | timestamp |  | Прочитано в |  |
| `percent` | integer |  | Процент |  |
| `parent_id` | reference | [`tasks`](#tasks) | Parent |  |
| `progress` | integer |  | Прогресс |  |
| `row_color` | varchar |  | Цвет | F |
| `instance_id` | integer |  | Инстанция |  |
| `step_nn` | integer |  | Шаг |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `entity_pk` | varchar |  | PK Сущности |  |
| `approve_res_id` | reference | [`task_approve_res`](#task_approve_res) | Статус согласования |  |
| `is_rq` | boolean |  | Обязательная задача |  |
| `can_change_user` | boolean |  | Возможность изменения согласующего |  |
| `status_id` | reference | [`task_statuses`](#task_statuses) | Статус |  |
| `type_id` | reference | [`task_types`](#task_types) | Вид задачи |  |
| `approve_t_s_id` | reference | [`task_approve_t_s`](#task_approve_t_s) | Шаг шаблона согласования |  |
| `plan_dt` | timestamp |  | Запланированная дата |  |
| `can_add` | boolean |  | Возможность добавления |  |
| `iin` | varchar |  | ИИН подписанта (ЭЦП) |  |
| `orgname` | varchar |  | Организация подписанта (ЭЦП) |  |
| `cn` | varchar |  | CN сертификата (ЭЦП) |  |
| `fio` | varchar |  | ФИО подписанта (ЭЦП) |  |
| `bin` | varchar |  | БИН подписанта (ЭЦП) |  |
| `cms` | longtext |  | Подпись CMS (ЭЦП) |  |
| `reason` | varchar |  | Комментарии |  |
| `filluser_id` | reference | [`task_approve_filluser`](#task_approve_filluser) | Заполнить пользователем |  |
| `prev_due_at` | timestamp |  | Предыдущий срок |  |
| `prev_manager_id` | reference | [`users`](#users) | Предыдущий исполнитель |  |
| `req_due_at` | date |  | Запрашиваемый срок |  |
| `closed_dt` | timestamp |  | Дата закрытия задачи |  |
| `hide_from_initiator` | boolean |  | Скрывать задачу от инициатора |  |
| `dbl` | boolean |  | Дубликат задачи |  |
| `use_ng_if` | boolean |  | Использовать условие |  |
| `ng_if` | longtext |  | Условие |  |
| `mark_delete` | boolean |  | Пометка на удаление |  |
| `noedit_due` | boolean |  | Запрет коррекции срока |  |
| `nn` | integer |  | Подпункт |  |
| `use_365` | boolean |  | Использовать 365 дней |  |
| `can_empty_user_id` | boolean |  | Можно не указывать пользователя |  |
| `role_id` | reference | [`roles`](#roles) | Роль |  |
| `assigned_by` | reference | [`users`](#users) | Кем назначен |  |
| `repeat_time_parent_id` | reference | [`tasks`](#tasks) | Родительская задача повтора |  |
| `repeat_time_id` | reference | [`task_repeat_times`](#task_repeat_times) | Повторять задачу |  |
| `all_day` | boolean |  | Весь день |  |
| `hand_sign_file_id` | reference | [`files`](#files) | Файл собственноручной подписи |  |
| `query_code` | longtext |  |  |  |
| `workspace_id` | reference | [`projects_workspace`](#projects_workspace) | Этап/Доска |  |
| `project_id` | reference | [`projects`](#projects) | Проект |  |
| `prior_id` | reference | [`task_prior`](#task_prior) | Приоритет |  |
| `managers` | jsonb |  | Сотрудники |  |
| `start_date` | timestamp |  | Дата начала |  |
| `marks` | jsonb |  | Метки |  |
| `subscribers` | jsonb |  | Подписаны на уведомления |  |
| `wallpaper` | jsonb |  | Обложка |  |
| `is_archive` | boolean |  | Архивная |  |
| `workspace_s_id` | reference | [`projects_workspace_tstatus`](#projects_workspace_tstatus) | Список |  |
| `is_template` | boolean |  | Шаблон |  |
| `autoadd` | boolean |  | Автодобавленный |  |
| `approve_type_id` | reference | [`task_approve_type`](#task_approve_type) | Тип согласования |  |
| `is_responsible` | boolean |  | Является ответственным |  |
| `is_group` | boolean |  | Группа задач |  |
| `status2_id` | reference | [`task_statuses`](#task_statuses) |  |  |
| `approve_res2_id` | reference | [`task_approve_res`](#task_approve_res) |  |  |
| `version_num` | integer |  |  |  |
| `version_uuid_v` | varchar |  |  |  |
| `version_instance_id` | integer |  |  |  |
| `version_entity_pk` | varchar |  |  |  |
| `users_companies_id` | reference | [`users_companies`](#users_companies) | Карточка сотрудника |  |

**Табличные части:** `tasks_task` → `tasks_task`.`tasks_id` (Подзадачи); `tasks_files` → `tasks_files`.`tasks_id` (Файлы); `tasks_fyi` → `tasks_fyi`.`tasks_id` (На ознакомление); `tasks_checklists` → `tasks_checklists`.`tasks_id` (Чек листы)

**На неё ссылаются:** `eds_row.task_id`, `its_overdue_tasks.tasks_id`, `notifications.task_id`, `task_hst.task_id`, `tasks.parent_id`, `tasks.repeat_time_parent_id`, `tasks_checklists.tasks_id`, `tasks_files.tasks_id`, `tasks_fyi.tasks_id`, `tasks_task.task_id`, `tasks_task.tasks_id`

<a id="tasks_checklists"></a>
#### `tasks_checklists` — Чек листы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `tasks_id` | reference | [`tasks`](#tasks) | tasks |  |
| `title` | varchar |  | Наименование | R |
| `checks` | jsonb |  | Подпункты |  |

**Табличные части:** `tasks_checklists_checks` → `tasks_checklists_checks`.`tasks_checklists_id` (Подзадачи)

**На неё ссылаются:** `tasks_checklists_checks.tasks_checklists_id`

<a id="tasks_checklists_checks"></a>
#### `tasks_checklists_checks` — Подзадачи

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `tasks_checklists_id` | reference | [`tasks_checklists`](#tasks_checklists) | Чек листы |  |
| `title` | varchar |  | Наименование | R |
| `due_to` | date |  | Срок | R |
| `manager` | reference | [`users`](#users) | Исполнитель | R |

<a id="tasks_files"></a>
#### `tasks_files` — Файлы

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `tasks_id` | reference | [`tasks`](#tasks) | tasks |  |
| `file_id` | reference | [`files`](#files) | Файл | R |

<a id="tasks_fyi"></a>
#### `tasks_fyi` — На ознакомление

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `tasks_id` | reference | [`tasks`](#tasks) | tasks |  |
| `user_id` | reference | [`users`](#users) | Пользователь | R |
| `fly_ok` | boolean |  | Ознакомлен | R |
| `fly_ok_dt` | timestamp |  | Дата ознакомления | R |

<a id="tasks_task"></a>
#### `tasks_task` — Подзадачи

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `tasks_id` | reference | [`tasks`](#tasks) | tasks |  |
| `task_id` | reference | [`tasks`](#tasks) | Подзадача | R |
| `control` | boolean |  | Контроль |  |

<a id="template_funcs"></a>
#### `template_funcs` — Функции для шаблонов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `warning_text` | longtext |  | Текст предупреждения |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `script` | longtext |  | Скрипт |  |

**На неё ссылаются:** `data_types_fmt.template_func_id`

<a id="tests_sla_req_stat"></a>
#### `tests_sla_req_stat` — Статус запроса

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

<a id="translates"></a>
#### `translates` — Translates

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `en` | varchar |  | English |  |
| `ru` | varchar |  | Русский |  |
| `kk` | varchar |  | Казахский |  |
| `description` | varchar |  | Описание |  |
| `addinfo` | varchar |  | Дополнительная информация |  |
| `fr` | varchar |  | Французский |  |
| `ch` | varchar |  | Китайский |  |
| `title` | varchar |  | Наименование |  |

<a id="trash"></a>
#### `trash` — Корзина

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `entity_uuid` | varchar |  | UUID Записи | U |

<a id="trello_backgrounds"></a>
#### `trello_backgrounds` — Обложки для карточек

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `color` | varchar |  | Цвет |  |
| `file_id` | reference | [`files`](#files) | Файл |  |
| `is_img` | boolean |  | Картинка |  |
| `is_template` | boolean |  | Шаблонный |  |

<a id="trello_backgrounds_work"></a>
#### `trello_backgrounds_work` — Задний фон для досок

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `is_template` | boolean |  | Шаблонный |  |
| `color` | varchar |  | Цвет |  |
| `is_img` | boolean |  | Картинка |  |
| `file_id` | reference | [`files`](#files) | Файл |  |

<a id="twofa"></a>
#### `twofa` — twofa

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `user_id` | integer |  | Пользователь |  |
| `device` | varchar |  |  |  |
| `status` | integer |  | status (2 -pending, 1 - ok) |  |
| `expired_dt` | timestamp |  | Дата истечения |  |

<a id="ui_attr_event"></a>
#### `ui_attr_event` — Виды событий атрибутов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `entity_attrs_ui_event.ui_attr_event_id`

<a id="ui_block_tpl"></a>
#### `ui_block_tpl` — Шаблоны UI-Блоков

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `angular_template` | longtext |  | Angular template |  |
| `for_pages_ui_block` | boolean |  | Для блоков страниц |  |
| `for_bp_points_ui_block` | boolean |  | Для блоков в формах UserTask |  |
| `template` | longtext |  | Шаблон |  |

**На неё ссылаются:** `bp_points_ui_blocks.ui_block_tpl_id`, `entity_types.default_ui_block_tpl_id`, `entity_types_pagegen_b.ui_block_tpl_id`, `pages_ui_blocks.ui_block_tpl_id`

<a id="ui_card"></a>
#### `ui_card` — UI Cards

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `template3` | longtext |  | Шаблон3 |  |

**Табличные части:** `ui_card_ds` → `ui_card_ds`.`card_id` (Источники данных)

**На неё ссылаются:** `page_card.card_id`, `ui_card_ds.card_id`

<a id="ui_card_ds"></a>
#### `ui_card_ds` — Источники данных

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `card_id` | reference | [`ui_card`](#ui_card) | Карточка |  |
| `code` | varchar |  | Код источника данных |  |

**Табличные части:** `ui_card_ds_field` → `ui_card_ds_field`.`ds_id` (Поля)

**На неё ссылаются:** `page_card_ds.card_ds_id`, `ui_card_ds_field.ds_id`

<a id="ui_card_ds_field"></a>
#### `ui_card_ds_field` — UI Card Datasource field

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `ds_id` | reference | [`ui_card_ds`](#ui_card_ds) | Источник данных |  |

**На неё ссылаются:** `page_card_ds_field.ui_card_ds_field_id`

<a id="ui_chart"></a>
#### `ui_chart` — Графики

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `img_url` | varchar |  | Ссылка картинки |  |
| `angular` | boolean |  | Angular Chart |  |
| `angular_code` | varchar |  | Angular Code |  |
| `angular_template` | longtext |  | Angular Template |  |

**На неё ссылаются:** `reports_chart.ui_chart_id`, `ui_chart_tpl.ui_chart_id`

<a id="ui_chart_tpl"></a>
#### `ui_chart_tpl` — Шаблон диаграммы

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `ui_chart_id` | reference | [`ui_chart`](#ui_chart) | Диаграмма |  |

<a id="ui_code_param"></a>
#### `ui_code_param` — Параметры

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `ui_code_wizard_id` | reference | [`ui_code_wizard`](#ui_code_wizard) | Code Wizard |  |
| `code` | varchar |  | Код параметра | R |
| `title` | varchar |  | Наименование параметра | R |
| `select_query_id` | reference | [`queries`](#queries) | Запрос выборки |  |
| `select_query_field` | varchar |  | Поле для выборки |  |
| `default_value` | longtext |  | Значение по умолчанию |  |
| `is_array` | boolean |  | Массив |  |

<a id="ui_code_templates"></a>
#### `ui_code_templates` — Шаблоны кодирования

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `template` | longtext |  | Шаблон |  |

<a id="ui_code_wizard"></a>
#### `ui_code_wizard` — Code Wizard

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `template` | longtext |  | Шаблон |  |
| `lang_id` | reference | [`ui_code_wizard_lang`](#ui_code_wizard_lang) | Language |  |

**Табличные части:** `ui_code_param` → `ui_code_param`.`ui_code_wizard_id` (Параметры)

**На неё ссылаются:** `ui_code_param.ui_code_wizard_id`

<a id="ui_code_wizard_lang"></a>
#### `ui_code_wizard_lang` — Wizard language

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `ui_code_wizard.lang_id`

<a id="ui_comp_params"></a>
#### `ui_comp_params` — Параметры компонентов

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `comp_id` | reference | [`ui_components`](#ui_components) | Компонент | RO |
| `attr` | varchar |  | Атрибут | RO |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `lookup_page_id` | reference | [`pages`](#pages) | Страница выборки |  |
| `help_html` | longtext |  | Помощь по параметру |  |

**На неё ссылаются:** `bp_points_ui_blocks_n_cpv.param_id`, `bp_process_var_uicmp.ui_comp_param_id`, `entity_attr_uicmps.ui_comp_param_id`, `pages_ui_blocks_n_cpv.param_id`, `report_params_cpv.param_id`, `table_part_cols_a_pv.param_id`

<a id="ui_comp_toolbox"></a>
#### `ui_comp_toolbox` — Компоненты в инструментах

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование | R |
| `ui_comp_id` | reference | [`ui_components`](#ui_components) | Компонент | R |
| `default_data_type_id` | reference | [`data_types`](#data_types) | Тип данных по умолчанию | R |
| `ui_comp_icon_link` | varchar |  | Ссылка на иконку | F |
| `len` | integer |  | Длина |  |
| `prefix` | varchar |  | Префикс |  |
| `entity_link_id` | reference | [`entities`](#entities) | Ссылка на сущность |  |

<a id="ui_component_data_types"></a>
#### `ui_component_data_types` — Компоненты для типов данных

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `component_id` | reference | [`ui_components`](#ui_components) | Component |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

<a id="ui_components"></a>
#### `ui_components` — Components

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `icon_link` | varchar |  | Ссылка на иконку |  |
| `ng_template` | longtext |  | AngularJs Шаблон | R |
| `ng_ctrl_template` | longtext |  | AngularJs Шаблон контроллера |  |
| `ng_tp_template` | longtext |  | AngularJs Шаблон в табличной части |  |
| `ng_template3` | longtext |  | AngularJs Шаблон v3 |  |
| `ng_ctrl_template3` | longtext |  | AngularJs Шаблон контроллера |  |
| `ng_tp_template3` | longtext |  | AngularJs Шаблон Табличной части 3 |  |
| `ng_tp_cross_template` | longtext |  | AngularJs Шаблон для Cross Табличной части |  |
| `angular_template` | longtext |  | Angular template |  |
| `angular_class_template` | longtext |  | Angular Шаблон Класса |  |
| `angular_tp_template` | longtext |  | Angular table part template |  |
| `svg_url` | varchar |  | SVG URL |  |

**Табличные части:** `ui_comp_params` → `ui_comp_params`.`comp_id` (Параметры)

**На неё ссылаются:** `bp_points_ui_blocks_n.ui_comp_id`, `bp_process_vars.ui_comp_id`, `data_types.ui_default_component_id`, `entity_attrs.ui_component_id`, `filter_set_cols.ui_comp_id`, `pages_ui_blocks_n.ui_comp_id`, `params.component_id`, `report_params.ui_comp_id`, `table_part_cols.ui_comp_id`, `table_part_cols_a.ui_comp_id`, `ui_comp_params.comp_id`, `ui_comp_toolbox.ui_comp_id`, `ui_component_data_types.component_id`

<a id="ui_containers"></a>
#### `ui_containers` — Containers

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `template` | longtext |  | Шаблон |  |

<a id="ui_icon"></a>
#### `ui_icon` — UI Icons

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `type_id` | reference | [`ui_icon_type`](#ui_icon_type) | Тип |  |
| `group_id` | reference | [`ui_icon_group`](#ui_icon_group) | Группа иконок |  |
| `icon` | varchar |  | Иконка |  |
| `icon_value` | varchar |  | Значение иконки |  |

<a id="ui_icon_group"></a>
#### `ui_icon_group` — Группы иконок

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `ui_icon.group_id`

<a id="ui_icon_type"></a>
#### `ui_icon_type` — Виды иконок

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `ui_icon.type_id`

<a id="ui_peopleavatar"></a>
#### `ui_peopleavatar` — UI People Avatar

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `url` | varchar |  |  |  |
| `male` | boolean |  | Мужской |  |
| `female` | boolean |  | Женский |  |
| `blonde` | boolean |  | Блондин/Блондинка |  |
| `red` | boolean |  | Рыжий/Рыжая |  |
| `beard` | boolean |  | Борода |  |
| `brown` | boolean |  | Шатен |  |

<a id="ui_quick_action"></a>
#### `ui_quick_action` — Быстрые действия

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `icon` | varchar |  | Icon |  |
| `dscr` | varchar |  | Описание |  |
| `page_id` | reference | [`pages`](#pages) | Страница |  |

**Табличные части:** `ui_quick_action_role` → `ui_quick_action_role`.`action_id` (Роли)

**На неё ссылаются:** `ui_quick_action_role.action_id`

<a id="ui_quick_action_role"></a>
#### `ui_quick_action_role` — Быстрые действия ролей

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `role_id` | reference | [`roles`](#roles) | Role |  |
| `action_id` | reference | [`ui_quick_action`](#ui_quick_action) | Действие |  |

<a id="ui_widths"></a>
#### `ui_widths` — Ширина

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `css_class` | varchar |  | CSS класс | R |

**На неё ссылаются:** `bp_point_vars.ui_width_id`, `bp_points_ui_blocks.ui_width_id`, `bp_points_ui_blocks_n.ui_width_id`, `bp_process_vars.ui_width_id`, `dashboards_ava_page.ui_width_id`, `dashboards_page.ui_width_id`, `entity_attrs.ui_width_id`, `entity_ui_blocks.ui_width_id`, `pages_ui_blocks.ui_width_id`, `pages_ui_blocks_n.ui_width_id`, `report_params.ui_width`

<a id="user_cont"></a>
#### `user_cont` — Контактная информация

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `users_id` | reference | [`users`](#users) | Users |  |
| `view_txt` | varchar |  | Представление |  |
| `xml_value` | longtext |  | Значение полей |  |
| `strana` | varchar |  | Страна |  |
| `region` | varchar |  | Регион |  |
| `gorod` | varchar |  | Город |  |
| `adres_ep` | varchar |  | АдресЕП |  |
| `nomer_telefona` | varchar |  | Номер телефона |  |
| `nomer_telefona_bk` | varchar |  | Номер телефона без кодов |  |
| `begin_dt` | timestamp |  | Действует с |  |
| `view_kk` | varchar |  | Представление Каз |  |
| `tarif` | integer |  | Тариф |  |
| `type_id` | reference | [`cont_types`](#cont_types) | Тип |  |

<a id="user_dep"></a>
#### `user_dep` — Подразделения пользователя

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `users_id` | reference | [`users`](#users) | Users |  |
| `dep_id` | reference | [`deps`](#deps) | Подразделение |  |

<a id="user_devices"></a>
#### `user_devices` — Устройства пользователей

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `token` | varchar |  | Token |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `twofa` | boolean |  | Пройден 2FA |  |

<a id="user_file"></a>
#### `user_file` — Файлы пользователя

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `folder_id` | reference | [`user_folder`](#user_folder) | Папка |  |
| `file_id` | reference | [`files`](#files) | Файл |  |

<a id="user_folder"></a>
#### `user_folder` — Папки пользователя

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |

**На неё ссылаются:** `user_file.folder_id`

<a id="user_module_dev"></a>
#### `user_module_dev` — Разработчик модулей

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |

<a id="user_params"></a>
#### `user_params` — user_params

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `param_id` | reference | [`params`](#params) | Параметр |  |
| `value` | varchar |  | Значение |  |

<a id="user_push_logs"></a>
#### `user_push_logs` — Пуш уведомления пользователей

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `body` | varchar |  | Тело |  |
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `data` | text |  | Данные |  |

<a id="user_roles"></a>
#### `user_roles` — User's roles

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `role_id` | reference | [`roles`](#roles) | Роль |  |
| `ldap_id` | reference | [`ldaps`](#ldaps) | LDAP |  |
| `mark_delete` | boolean |  | Пометка на удаление |  |

<a id="user_session"></a>
#### `user_session` — Сессия пользователя

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `user_id` | reference | [`users`](#users) | Пользователь |  |
| `last_active_at` | timestamp |  | Последняя активность |  |
| `sess` | varchar |  | Сессия | U |

<a id="user_stat"></a>
#### `user_stat` — Статусы сотрудников

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `row_color` | varchar |  | Цвет строки |  |

**На неё ссылаются:** `users.stat_id`

<a id="user_vars"></a>
#### `user_vars` — User vars

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `user_entity_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Польз. атрибут | R |
| `field_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `entity_attrs.default_user_var_id`, `entity_attrs.on_update_user_var_id`, `entity_cus_attrs.default_user_var_id`, `entity_cus_attrs.on_update_user_var_id`

<a id="users"></a>
#### `users` — Users

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Имя | R |
| `email` | varchar |  | Email | U |
| `device_token` | varchar |  | Token устройства |  |
| `experience_year` | integer |  | Стаж | F |
| `account_id` | reference | [`accounts`](#accounts) | Клиент |  |
| `experience_month` | integer |  | Стаж часть в месяцах | F |
| `dep_id` | reference | [`deps`](#deps) | Подразделение |  |
| `mobile` | varchar |  | Mobile |  |
| `ldap_id` | reference | [`ldaps`](#ldaps) | LDAP |  |
| `avatar_url` | varchar |  | Аватар |  |
| `lm_user_id` | reference | [`users`](#users) | Руководитель |  |
| `login` | varchar |  | Логин | U |
| `is_locked` | boolean |  | Заблокирован? |  |
| `code` | varchar |  | ID физ лица | UO |
| `code_hr` | varchar |  | Код |  |
| `city_id` | reference | [`cities`](#cities) | Город |  |
| `reg_channel` | varchar |  | Канал регистрации |  |
| `last_channel` | varchar |  | Последний канал |  |
| `pass_expired_at` | timestamp |  | Истекает пароль |  |
| `login_without_password` | boolean |  | Вход Без пароля |  |
| `password` | varchar |  | Пароль |  |
| `company_id` | reference | [`companies`](#companies) | Департамент |  |
| `is_deleted` | boolean |  | Удален |  |
| `roles` | varchar |  | Роли | F |
| `is_delete` | boolean |  | Пометка на удаление |  |
| `orgdep_id` | reference | [`orgdep`](#orgdep) | Подразделение |  |
| `is_arch` | boolean |  | В архив |  |
| `skk_is_provider` | boolean |  | Поставщик? |  |
| `skk_iin` | varchar |  | ИИН |  |
| `jobtitle` | varchar |  | Должность | F |
| `title_dp` | varchar |  | ФИО в дательном падеже |  |
| `title_rp` | varchar |  | ФИО в родительном падеже |  |
| `last_passwords` | longtext |  | Последние пароли |  |
| `stat_id` | reference | [`user_stat`](#user_stat) | Статус |  |
| `staffid` | varchar |  | Табельный номер |  |
| `begin_work` | date |  | Дата начала работы |  |
| `project_id` | reference | [`projects`](#projects) | Проект |  |
| `bday` | date |  | День рождения |  |
| `age` | integer |  | Возраст | F |
| `ext_code` | varchar |  | Внешний код |  |
| `is_archive` | boolean |  | Не использовать |  |
| `sex_fl` | reference | [`sex`](#sex) | Пол |  |
| `short_name` | varchar |  | Краткое имя |  |
| `cms` | longtext |  |  |  |
| `serial_number` | varchar |  |  |  |
| `bin` | varchar |  | БИН компании | F |
| `office_loc_id` | reference | `its_r_offices` | Локация офиcа |  |
| `office_tel_number` | varchar |  | Рабочий городской номер |  |
| `short_tel_number` | varchar |  | Короткий номер (телефона) |  |
| `user_type` | reference | [`users_type`](#users_type) | Тип пользователя |  |
| `its_cli_id` | reference | `its_cli` | Клиент |  |
| `phone` | varchar |  | Телефон |  |
| `active_uc` | reference | [`users_companies`](#users_companies) | Действующая карточка |  |
| `title_kk_dp` | varchar |  | ФИО в дат падеже каз |  |
| `title_kk_rp` | varchar |  | ФИО в родительном падеже (каз) |  |
| `title_tp` | varchar |  | ФИО в творительном падеже |  |
| `job_title_id` | reference | [`job_titles`](#job_titles) | Должность |  |
| `title_vp` | varchar |  | ФИО в винительном падеже |  |
| `title_kk_tp` | varchar |  | ФИО имя в творительном падеже (каз) |  |
| `title_kk` | varchar |  | ФИО имя (каз) |  |
| `person_id` | reference | [`persons`](#persons) | Физические лица |  |
| `telegram_chat_id` | varchar |  | Telegram ID (для оповещений через бот damubpm_notify) |  |
| `google_access_token` | longtext |  | Google Access Token |  |
| `google_email` | varchar |  | Google Email | U |
| `iin` | varchar |  | ИИН |  |

**Табличные части:** `user_roles` → `user_roles`.`user_id` (Роли); `user_dep` → `user_dep`.`users_id` (Подразделения пользователей); `users_project` → `users_project`.`users_id` (Проекты); `users_companies` → `users_companies`.`users_id` (Карточка сотрудника); `user_cont` → `user_cont`.`users_id` (Контактная информация); `emp_gph` → `emp_gph`.`users_id` (Карточка ГПХ); `users_alternate` → `users_alternate`.`users_id` (Заместители); `its_overdue_tasks` → `its_overdue_tasks`.`users_id` (Просроченные задачи); `users_loginas` → `users_loginas`.`users_id` (Переключения)

**На неё ссылаются:** `accounts.head_user_id`, `accounts.manager_id`, `auth_tokens.user_id`, `bp_point_jrns.user_id`, `bp_points.actor_user_id`, `bp_task_actors.user_id`, `bp_tasks.closed_by`, `bp_tasks.user_id`, `bp_tasks_arc.closed_by`, `bp_tasks_arc.user_id`, `changed_rows.user_id`, `cms_p_editor.user_id`, `companies.superviser`, `companies_registrator.user_id`, `core_comments_users.user_id`, `dashboards_ava_page_user.user_id`, `dep_grp_type_defuser.user_id`, `dep_grp_user.user_id`, `deps.manager_id`, `deps_head.user_id`, `di_chs.manager_id`, `emp_gph.users_id`, `error_logs.user_id`, `exp_templates_user.user_id`, `files_editing.user_id`, `files_otl.user_id`, `filter_save_users.user_id`, `filter_set_users.user_id`, `fods_collab.last_user_id`, `fods_collab.saved_by`, `fods_collab_ops.user_id`, `fodt_collab.last_user_id`, `fodt_collab.saved_by`, `fodt_collab_ops.user_id`, `fodt_tpl_sessions.user_id`, `global_msg.sender_user_id`, `global_msg_tagged.user_id`, `inagro_division.user_id`, `its_cognos_matrix.user_id`, `its_d_hr_termination.editor_user_id`, `its_d_hr_termination.representative_id`, `its_overdue_tasks.users_id`, `last_password.user_id`, `locked_rows.unlocked_user_id`, `login_logs.user_id`, `notifications.manager_id`, `password_resets.user_id`, `portfolio_user.user_id`, `projects_user.user_id`, `projects_workspace_users.user_id`, `read_rows.user_id`, `recent_rows.user_id`, `task_approve_t.user_id`, `task_approve_t_s.user_id`, `task_staff.user_id`, `tasks.assigned_by`, `tasks.manager_id`, `tasks.prev_manager_id`, `tasks_checklists_checks.manager`, `tasks_fyi.user_id`, `user_cont.users_id`, `user_dep.users_id`, `user_devices.user_id`, `user_file.user_id`, `user_folder.user_id`, `user_module_dev.user_id`, `user_params.user_id`, `user_push_logs.user_id`, `user_roles.user_id`, `user_session.user_id`, `users.lm_user_id`, `users_alternate.user_id`, `users_alternate.users_id`, `users_companies.adm_header_id`, `users_companies.func_header_id`, `users_companies.users_id`, `users_diff_dep.users_id`, `users_diff_dep.userss_id`, `users_group_tp.user_id`, `users_loginas.user_id`, `users_loginas.users_id`, `users_project.users_id`

<a id="users_alternate"></a>
#### `users_alternate` — Заместители

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `users_id` | reference | [`users`](#users) | Users |  |
| `user_id` | reference | [`users`](#users) | Заместитель | R |
| `date1` | date |  | Дата начала замещения | R |
| `date2` | date |  | Дата окончания замещения | R |
| `is_active` | boolean |  | Активный заместитель |  |

<a id="users_companies"></a>
#### `users_companies` — Карточка сотрудника

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `users_id` | reference | [`users`](#users) | Физ. лицо |  |
| `company_id` | reference | [`companies`](#companies) | Организация |  |
| `its_greydy_id` | reference | `its_greydy` | Грэйд |  |
| `code` | varchar |  | ID сотрудника | UO |
| `is_arch` | boolean |  | В архив |  |
| `code_hr` | varchar |  | Код сотрудника |  |
| `staff_type_id` | reference | [`staff_type`](#staff_type) | Тип персонала |  |
| `position_level_id` | reference | [`hr_position_level`](#hr_position_level) | Уровень должности |  |
| `task_staff_id` | reference | [`task_staff`](#task_staff) | Руководитель организации |  |
| `begin_date` | date |  | Дата отсчета |  |
| `experience` | integer |  | Корпоративный стаж | F |
| `adm_header_id` | reference | [`users`](#users) | Административный руководитель |  |
| `func_header_id` | reference | [`users`](#users) | Функциональный руководитель |  |
| `emp_type` | varchar |  | Вид занятости |  |
| `contract_number` | varchar |  | Номер договора |  |
| `contract_date` | date |  | Дата договора |  |
| `bin` | varchar |  | БИН организации | F |
| `deps_id` | reference | [`deps`](#deps) | Подразделение |  |
| `is_delete` | boolean |  | Пометка на удаление |  |
| `project_id` | reference | [`projects`](#projects) | Проект |  |
| `division` | varchar |  | Дивизион | F |
| `holding_id` | reference | [`holding`](#holding) | Компания | F |
| `staff_position_id` | reference | [`staff_position`](#staff_position) | Штатная должность |  |
| `work_type_id` | reference | [`work_type`](#work_type) | Вид занятости |  |
| `inagro_top_id` | reference | [`inagro_top`](#inagro_top) | Топ | F |
| `position_family_id` | reference | [`hr_position_family`](#hr_position_family) | Семейство должностей |  |
| `remaining_vacation` | integer |  | Неиспользованных отпускных дней |  |

**Табличные части:** `users_companies_discip` → `users_companies_discip`.`users_companies_id` (Дисциплинарные взыскания)

**На неё ссылаются:** `deps.users_companies_id`, `its_d_hr_termination.users_companies_id`, `task_staff.users_companies_id`, `tasks.users_companies_id`, `users.active_uc`, `users_companies_discip.users_companies_id`

<a id="users_companies_discip"></a>
#### `users_companies_discip` — Дисциплинарные взыскания

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `users_companies_id` | reference | [`users_companies`](#users_companies) | Карточка сотрудника |  |
| `dscr` | text |  | Комментарии по дисциплинарному взысканию |  |
| `type_id` | reference | `its_discip_type` | Вид |  |
| `reason` | text |  | Основание |  |
| `doc_date` | date |  | Дата приказа |  |
| `doc_num` | varchar |  | Номер приказа |  |
| `code` | varchar |  |  | U |

<a id="users_diff_dep"></a>
#### `users_diff_dep` — Подчинённые

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `users_id` | reference | [`users`](#users) | Users |  |
| `userss_id` | reference | [`users`](#users) | Сотрудники | R |

<a id="users_group"></a>
#### `users_group` — Группы пользователей

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `owner_dep_id` | reference | [`deps`](#deps) | Владелец | R |

**Табличные части:** `users_group_tp` → `users_group_tp`.`users_group_id` (Пользователи в группе)

**На неё ссылаются:** `users_group_tp.users_group_id`

<a id="users_group_tp"></a>
#### `users_group_tp` — Пользователи в группе

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `users_group_id` | reference | [`users_group`](#users_group) | Группы пользователей |  |
| `user_id` | reference | [`users`](#users) | Пользователь | R |

<a id="users_loginas"></a>
#### `users_loginas` — Переключения

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `users_id` | reference | [`users`](#users) | Users |  |
| `user_id` | reference | [`users`](#users) | Пользователь | R |

<a id="users_project"></a>
#### `users_project` — Проекты

*модуль `core`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `users_id` | reference | [`users`](#users) | Users |  |
| `project_id` | reference | [`projects`](#projects) | Проект |  |

<a id="users_type"></a>
#### `users_type` — Тип пользователя

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `users.user_type`

<a id="value_backups"></a>
#### `value_backups` — Резервные копии данных

*модуль `core`; тип `document`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `entity_id` | reference | [`entities`](#entities) | Сущность |  |
| `backup` | longtext |  | Резервная копия |  |
| `url` | text |  | Выборка данных |  |
| `posted` | boolean |  | Проведен |  |
| `move_id` | reference | [`acc_moves`](#acc_moves) | Движение |  |

<a id="websocket_scripts"></a>
#### `websocket_scripts` — Скрипты Web Socket

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `script` | longtext |  | Script |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |

<a id="white_email_list"></a>
#### `white_email_list` — Белый список E-mail

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | E-mail | U |
| `code` | varchar |  | Код | UO |

<a id="widget_autoloads"></a>
#### `widget_autoloads` — Автозагружаемые виджеты

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | U |
| `title` | varchar |  | Наименование |  |
| `widget_id` | reference | [`widgets`](#widgets) | Виджет | O |
| `nn` | integer |  | Порядок загрузки | R |

<a id="widgets"></a>
#### `widgets` — Виджеты

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | RUO |
| `title` | varchar |  | Наименование | R |
| `dscr` | text |  | Описание |  |
| `template` | longtext |  | Шаблон |  |
| `module_id` | reference | [`modules`](#modules) | Модуль | R |
| `is_cache` | boolean |  | Кеширование |  |
| `template3` | longtext |  | Шаблон дизайна 3 |  |

**На неё ссылаются:** `dashboard_rows.widget_id`, `widget_autoloads.widget_id`

<a id="work_type"></a>
#### `work_type` — Вид занятости

*модуль `core`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |

**На неё ссылаются:** `users_companies.work_type_id`

### Модуль BPMS


<a id="bp_actor_types"></a>
#### `bp_actor_types` — Actor Types

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `bp_points.actor_type_id`

<a id="bp_actors"></a>
#### `bp_actors` — BP Actors

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `sql_query` | longtext |  | SQL запрос |  |
| `is_auto` | boolean |  | Is Auto |  |
| `is_query` | boolean |  | Запрос |  |
| `is_role` | boolean |  | Is Role |  |
| `role_id` | reference | [`roles`](#roles) | Role |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |

**На неё ссылаются:** `bp_points.actor_id`

<a id="bp_at_langs"></a>
#### `bp_at_langs` — Язык программирования

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `detail_id` | reference | [`details`](#details) | Детализация |  |
| `template` | longtext |  | Шаблон |  |

<a id="bp_at_usertasks"></a>
#### `bp_at_usertasks` — AT User Tasks

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `point_id` | reference | [`bp_points`](#bp_points) | Пункт |  |
| `at_id` | reference | [`bp_ats`](#bp_ats) | Auto Test |  |

**На неё ссылаются:** `bp_at_ut_vars.ut_id`

<a id="bp_at_ut_vars"></a>
#### `bp_at_ut_vars` — Переменные

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `ut_id` | reference | [`bp_at_usertasks`](#bp_at_usertasks) | UserTask |  |
| `var_id` | reference | [`bp_process_vars`](#bp_process_vars) | Var |  |
| `value` | longtext |  | Value |  |

<a id="bp_ats"></a>
#### `bp_ats` — Auto Tests

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `process_id` | reference | [`bp_processes`](#bp_processes) | Процесс |  |

**Табличные части:** `bp_at_usertasks` → `bp_at_usertasks`.`at_id` (Задачи Автотестов)

**На неё ссылаются:** `bp_at_usertasks.at_id`

<a id="bp_instances"></a>
#### `bp_instances` — Журнал процессов

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `process_id` | reference | [`bp_processes`](#bp_processes) | Процесс |  |
| `is_terminated` | boolean |  | Прерван |  |
| `is_finished` | boolean |  | Завершено |  |
| `parent_id` | reference | [`bp_instances`](#bp_instances) | Parent Instance |  |
| `parent_task_id` | reference | [`bp_tasks`](#bp_tasks) | Parent Task |  |
| `error_text` | varchar |  | Error Text |  |
| `entity_pk` | integer |  | Связь записи с процессом |  |
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `start_ts` | timestamp |  | Start TS |  |
| `finish_ts` | timestamp |  | Завершение |  |
| `finish_point_id` | reference | [`bp_points`](#bp_points) | Завершающая точка |  |
| `parent_point_id` | reference | [`bp_points`](#bp_points) | Шаг-инициатор |  |
| `row_color` | varchar |  | Цвет |  |
| `instance_id` | integer |  | Инстанция | F |
| `ms` | integer |  | МС | F |
| `refuse_final_step` | boolean |  | Ошибка |  |
| `root_uuid` | varchar |  | Корневой UUID |  |

**Табличные части:** `bp_instance_tasks` → `bp_tasks`.`instance_id` (Задачи); `bp_instances_childs` → `bp_instances`.`parent_id` (Дочерние процессы)

**На неё ссылаются:** `bp_instances.parent_id`, `bp_instances_arc.parent_id`, `bp_point_jrns.instance_id`, `bp_point_waits.instance_id`, `bp_tasks.instance_id`, `bp_tasks_arc.instance_id`

<a id="bp_instances_arc"></a>
#### `bp_instances_arc` — Журнал процессов (архив)

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `entity_pk` | integer |  | Связь записи с процессом |  |
| `error_text` | varchar |  | Error Text |  |
| `finish_point_id` | integer | [`bp_points`](#bp_points) (логич.) | Завершающая точка |  |
| `finish_ts` | timestamp |  | Завершение |  |
| `instance_id` | integer |  | Инстанция | F |
| `is_finished` | boolean |  | Завершено |  |
| `is_terminated` | boolean |  | Прерван |  |
| `ms` | integer |  | МС |  |
| `parent_id` | integer | [`bp_instances`](#bp_instances) (логич.) | Parent Instance |  |
| `parent_point_id` | integer | [`bp_points`](#bp_points) (логич.) | Шаг-инициатор |  |
| `parent_task_id` | integer | [`bp_tasks`](#bp_tasks) (логич.) | Parent Task |  |
| `process_id` | integer | [`bp_processes`](#bp_processes) (логич.) | Процесс |  |
| `refuse_final_step` | boolean |  | Ошибка |  |
| `root_uuid` | varchar |  | Корневой UUID |  |
| `row_color` | varchar |  | Цвет |  |
| `start_ts` | timestamp |  | Start TS |  |
| `title` | varchar |  | Наименование |  |

<a id="bp_point_action_types"></a>
#### `bp_point_action_types` — BP Point Action Types

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `point_type_id` | reference | [`bp_point_types`](#bp_point_types) | Point type |  |

<a id="bp_point_css_classes"></a>
#### `bp_point_css_classes` — Point Css Classes

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `bgcolor` | varchar |  | Цвет фона |  |

**На неё ссылаются:** `bp_points.css_class_id`

<a id="bp_point_datamaps"></a>
#### `bp_point_datamaps` — Сопоставление переменных

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `var_src` | reference | [`bp_process_vars`](#bp_process_vars) | Variable source |  |
| `var_dst` | reference | [`bp_process_vars`](#bp_process_vars) | Variable destination | RO |
| `point_id` | reference | [`bp_points`](#bp_points) | Point | O |
| `is_var` | boolean |  | Is Variable |  |
| `is_expr` | boolean |  | Is Expression |  |
| `expr` | text |  | Expression |  |
| `var_src_out` | reference | [`bp_process_vars`](#bp_process_vars) | Переменная на выход |  |
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |

<a id="bp_point_jrn_vars"></a>
#### `bp_point_jrn_vars` — BP переменные в журнале

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `jrn_id` | reference | [`bp_point_jrns`](#bp_point_jrns) | Journal |  |
| `point_var_id` | reference | [`bp_point_vars`](#bp_point_vars) | Point Variable |  |
| `value` | text |  | Value |  |

<a id="bp_point_jrns"></a>
#### `bp_point_jrns` — BP Point Journal

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `point_id` | reference | [`bp_points`](#bp_points) | Point |  |
| `exec_at` | timestamp |  | Exec At |  |
| `user_id` | reference | [`users`](#users) | User |  |
| `instance_id` | reference | [`bp_instances`](#bp_instances) | Instance |  |

**На неё ссылаются:** `bp_point_jrn_vars.jrn_id`

<a id="bp_point_scripts"></a>
#### `bp_point_scripts` — BP Point Scripts

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `point_id` | reference | [`bp_points`](#bp_points) | Point |  |
| `script_id` | reference | [`bp_scripts`](#bp_scripts) | Script |  |

<a id="bp_point_sf_output_vars"></a>
#### `bp_point_sf_output_vars` — Bind Переменных в переходах

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sf_id` | reference | [`bp_sequence_flows`](#bp_sequence_flows) | Переход |  |
| `var_id` | reference | [`bp_process_vars`](#bp_process_vars) | Variable |  |
| `is_rq` | boolean |  | Обязательно |  |
| `point_id` | reference | [`bp_points`](#bp_points) | Point |  |

<a id="bp_point_sfs"></a>
#### `bp_point_sfs` — Переходы задач

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `is_incoming` | boolean |  | Входящий? |  |
| `sf_id` | reference | [`bp_sequence_flows`](#bp_sequence_flows) | Переход | O |
| `point_id` | reference | [`bp_points`](#bp_points) | Point | O |
| `is_active` | boolean |  | Is Active |  |

<a id="bp_point_sub_types"></a>
#### `bp_point_sub_types` — BP Point Sub Types

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `bp_point_types.sub_type_id`

<a id="bp_point_types"></a>
#### `bp_point_types` — BP Point Types

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `sub_type_id` | reference | [`bp_point_sub_types`](#bp_point_sub_types) | SubType |  |
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `nn` | integer |  |  |  |
| `alias` | varchar |  | Alias |  |

**На неё ссылаются:** `bp_point_action_types.point_type_id`, `bp_points.type_id`

<a id="bp_point_vars"></a>
#### `bp_point_vars` — BP Point Variables

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `point_id` | reference | [`bp_points`](#bp_points) | Точка | O |
| `var_id` | reference | [`bp_process_vars`](#bp_process_vars) | Глобальная переменная | O |
| `is_input` | boolean |  | Is input |  |
| `is_output` | boolean |  | Is output |  |
| `is_jrn` | boolean |  |  |  |
| `is_rq` | boolean |  | Обязательно |  |
| `is_cond_rq` | boolean |  | Условно-обязательное |  |
| `cond_rq_ng_if` | text |  | Условие обязательности NG-IF |  |
| `cond_rq_lua_if` | text |  | Условие обязательности LUA |  |
| `nn` | integer |  | Порядковый номер |  |
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `ui_width_id` | reference | [`ui_widths`](#ui_widths) | Ширина |  |

**На неё ссылаются:** `bp_point_jrn_vars.point_var_id`

<a id="bp_point_waits"></a>
#### `bp_point_waits` — Ожидания в точках

*модуль `bpms`; тип `document`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `instance_id` | reference | [`bp_instances`](#bp_instances) | Instance |  |
| `point_id` | reference | [`bp_points`](#bp_points) | Point |  |
| `is_wait` | boolean |  | Ждем |  |
| `posted` | boolean |  | Проведен |  |
| `move_id` | reference | [`acc_moves`](#acc_moves) | Движение |  |

<a id="bp_points"></a>
#### `bp_points` — BP Points

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `type_id` | reference | [`bp_point_types`](#bp_point_types) | Type |  |
| `process_id` | reference | [`bp_processes`](#bp_processes) | Process |  |
| `is_loop` | boolean |  | Is Loop |  |
| `is_active` | boolean |  | Is Active |  |
| `role_id` | reference | [`roles`](#roles) | Role |  |
| `alias` | varchar |  | Alias |  |
| `do_title` | varchar |  | Текст действия |  |
| `usertask_page_id` | reference | [`pages`](#pages) | User Tasks Page |  |
| `script_type_id` | reference | [`bp_script_types`](#bp_script_types) | Script Type |  |
| `script_txt` | text |  | Script |  |
| `usertask_role_id` | reference | [`roles`](#roles) | Роль UserTask |  |
| `style` | varchar |  | Style |  |
| `form` | longtext |  | Форма |  |
| `subprocess_id` | reference | [`bp_processes`](#bp_processes) | SubProcess |  |
| `wsdl_uri` | varchar |  | WSDL URI |  |
| `wsdl_id` | reference | [`bp_wsdls`](#bp_wsdls) | WSDL Ref |  |
| `wsdl_from_ref` | boolean |  | WSDL from ref |  |
| `actor_id` | reference | [`bp_actors`](#bp_actors) | Actor |  |
| `on_task_create` | reference | [`bp_processes`](#bp_processes) | On Task Create |  |
| `is_auto` | boolean |  | Is Auto |  |
| `ut_kpi_view_min` | integer |  | Просмотр KPI |  |
| `ut_kpi_cls_min` | integer |  | KPI close |  |
| `step` | integer |  | Шаг |  |
| `refuse_final_step` | boolean |  | Финальный шаг отказа |  |
| `ut_kpi_cls_hour` | integer |  |  |  |
| `ut_kpi_cls_day` | integer |  |  |  |
| `is_timerevent` | boolean |  |  |  |
| `timer_min` | integer |  | Timer Minutes |  |
| `timer_hour` | integer |  | Часов |  |
| `timer_day` | integer |  | Дней |  |
| `by_timer` | boolean |  | По таймеру |  |
| `actor_type_id` | reference | [`bp_actor_types`](#bp_actor_types) | Actor Type |  |
| `actor_var_id` | reference | [`bp_process_vars`](#bp_process_vars) | Actor Variable |  |
| `actor_role_id` | reference | [`roles`](#roles) | Actor Role |  |
| `actor_user_id` | reference | [`users`](#users) | Actor User |  |
| `hide_endevent_form` | boolean |  | Не показывать финальную форму |  |
| `css_class_id` | reference | [`bp_point_css_classes`](#bp_point_css_classes) | Цвет |  |
| `wf_status_attr_value` | integer |  | Значение статуса |  |
| `ut_tpl_id` | reference | [`bp_ut_tpls`](#bp_ut_tpls) | Шаблон UserTask |  |
| `help_html` | longtext |  | Справочная информация |  |
| `show_in_my_tasks` | boolean |  | Показать в моих задачах |  |
| `warning_text` | longtext |  | Текст предупреждения |  |
| `angular_json` | longtext |  | Angular JSON |  |
| `angular_template` | longtext |  | Angular Template |  |
| `wf_status_attr_query` | varchar |  | Workflow status attribute query | F |
| `example_script` | longtext |  | Пример скрипта | F |
| `is_bp_tasks_on_add_script` | boolean |  | Run script on add task |  |

**Табличные части:** `bp_point_datamaps` → `bp_point_datamaps`.`point_id` (Соответствие переменных подпроцессов); `bp_point_sfs` → `bp_point_sfs`.`point_id` (Переходы); `bp_point_vars` → `bp_point_vars`.`point_id` (Переменные); `bp_points_ui_blocks` → `bp_points_ui_blocks`.`bp_points_id` (UI Блоки внутри формы точки процесса); `bp_points_cus_blocks` → `bp_points_cus_blocks`.`bp_points_id` (Кастомные вставки в UserTasks)

**На неё ссылаются:** `bp_at_usertasks.point_id`, `bp_instances.finish_point_id`, `bp_instances.parent_point_id`, `bp_instances_arc.finish_point_id`, `bp_instances_arc.parent_point_id`, `bp_point_datamaps.point_id`, `bp_point_jrns.point_id`, `bp_point_scripts.point_id`, `bp_point_sf_output_vars.point_id`, `bp_point_sfs.point_id`, `bp_point_vars.point_id`, `bp_point_waits.point_id`, `bp_points_cus_blocks.bp_points_id`, `bp_points_ui_blocks.bp_points_id`, `bp_tasks.point_id`, `bp_tasks_arc.point_id`

<a id="bp_points_cus_block_places"></a>
#### `bp_points_cus_block_places` — Места для кастомных блоков UserTask

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `bp_points_cus_blocks.place_id`

<a id="bp_points_cus_blocks"></a>
#### `bp_points_cus_blocks` — Кастомные вставки в UserTasks

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `bp_points_id` | reference | [`bp_points`](#bp_points) | BP Points |  |
| `place_id` | reference | [`bp_points_cus_block_places`](#bp_points_cus_block_places) | Место | R |
| `angular_template` | longtext |  | Angular Шаблон | R |
| `code` | varchar |  | Код | R |
| `title` | varchar |  | Наименование вставки | R |

<a id="bp_points_ui_blocks"></a>
#### `bp_points_ui_blocks` — UI Блоки внутри формы точки процесса

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `bp_points_id` | reference | [`bp_points`](#bp_points) | BP Points |  |
| `angular_template` | longtext |  | Angular Шаблон |  |
| `ui_width_id` | reference | [`ui_widths`](#ui_widths) | Ширина | R |
| `header_title` | varchar |  | Заголовок |  |
| `title` | varchar |  | Наименование | R |
| `nn` | integer |  | Порядок | R |
| `code` | varchar |  | Код блока | RO |
| `ng_if` | longtext |  | Условие отображения |  |
| `ui_block_tpl_id` | reference | [`ui_block_tpl`](#ui_block_tpl) | Шаблон UI блока |  |
| `is_auto` | boolean |  | Создан автоматически |  |

**Табличные части:** `bp_points_ui_blocks_n` → `bp_points_ui_blocks_n`.`bp_points_ui_blocks_id` (Элементы блока формы процесса)

**На неё ссылаются:** `bp_points_ui_blocks_n.bp_points_ui_blocks_id`

<a id="bp_points_ui_blocks_n"></a>
#### `bp_points_ui_blocks_n` — Элементы блока формы процесса

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `bp_points_ui_blocks_id` | reference | [`bp_points_ui_blocks`](#bp_points_ui_blocks) | UI Блоки внутри формы точки процесса |  |
| `var_id` | reference | [`bp_process_vars`](#bp_process_vars) | Переменная | O |
| `title` | varchar |  | Наименование |  |
| `ui_width_id` | reference | [`ui_widths`](#ui_widths) | Ширина | R |
| `ng_if` | longtext |  | Angular If |  |
| `nn` | integer |  | Порядок | R |
| `ui_comp_id` | reference | [`ui_components`](#ui_components) | Компонент |  |
| `t_id` | reference | [`bp_points_ui_blocks_n_t`](#bp_points_ui_blocks_n_t) | Тип |  |
| `logic` | longtext |  | Логика |  |
| `code` | varchar |  | Code | O |
| `html` | longtext |  | HTML |  |

**Табличные части:** `bp_points_ui_blocks_n_cpv` → `bp_points_ui_blocks_n_cpv`.`bp_points_ui_blocks_n_id` (Параметры переменной)

**На неё ссылаются:** `bp_points_ui_blocks_n_cpv.bp_points_ui_blocks_n_id`

<a id="bp_points_ui_blocks_n_cpv"></a>
#### `bp_points_ui_blocks_n_cpv` — Параметры переменной

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `bp_points_ui_blocks_n_id` | reference | [`bp_points_ui_blocks_n`](#bp_points_ui_blocks_n) | Элементы блока формы процесса |  |
| `param_id` | reference | [`ui_comp_params`](#ui_comp_params) | Параметр | RO |
| `value` | varchar |  | Значение | R |
| `code` | varchar |  | Code | O |

<a id="bp_points_ui_blocks_n_t"></a>
#### `bp_points_ui_blocks_n_t` — Типы элементов в блоке

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `bp_points_ui_blocks_n.t_id`

<a id="bp_process_actors"></a>
#### `bp_process_actors` — BP Process Actors

*модуль `bpms`; тип `reference`; родитель `bp_processes` по `bp_id`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `bp_id` | reference | [`bp_processes`](#bp_processes) | Business Process |  |
| `sql_query` | longtext |  | SQL запрос |  |
| `is_auto` | boolean |  | Is Auto |  |

<a id="bp_process_email_tpls"></a>
#### `bp_process_email_tpls` — Email шаблоны для процессов

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `process_id` | reference | [`bp_processes`](#bp_processes) | Бизнес-процесс |  |
| `detail_id` | reference | [`details`](#details) | Детализация |  |
| `code` | varchar |  | Код | U |
| `title` | varchar |  | Наименование |  |
| `template` | longtext |  | Шаблоны |  |

<a id="bp_process_form_types"></a>
#### `bp_process_form_types` — Типы форм процессов

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `bp_process_forms.type_id`

<a id="bp_process_form_vars"></a>
#### `bp_process_form_vars` — Переменные в форме бизнес-процесса

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `var_id` | reference | [`bp_process_vars`](#bp_process_vars) | Var |  |
| `form_id` | reference | [`bp_process_forms`](#bp_process_forms) | Форма |  |

<a id="bp_process_forms"></a>
#### `bp_process_forms` — Формы процесса

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `template` | longtext |  | Template |  |
| `process_id` | reference | [`bp_processes`](#bp_processes) | Process |  |
| `type_id` | reference | [`bp_process_form_types`](#bp_process_form_types) | Type |  |

**На неё ссылаются:** `bp_process_form_vars.form_id`

<a id="bp_process_roles"></a>
#### `bp_process_roles` — Process Roles

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `role_id` | reference | [`roles`](#roles) | Role | RO |
| `code` | varchar |  | Код |  |
| `can_run` | boolean |  | Can run |  |
| `title` | varchar |  | Описание |  |
| `process_id` | reference | [`bp_processes`](#bp_processes) | Процесс | RO |

<a id="bp_process_type_vars"></a>
#### `bp_process_type_vars` — Переменные в типах процессов

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование | R |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `is_input` | boolean | [`acc_cls`](#acc_cls) (логич.) | Is input |  |
| `entity_link_id` | reference | [`entities`](#entities) | Entity Link |  |
| `len` | integer |  | Длина |  |
| `is_output` | boolean |  | Is output |  |
| `uq` | boolean |  | Уникальный |  |
| `is_array` | boolean |  | Is Array |  |
| `is_rq` | boolean |  | Обязательно |  |
| `type_id` | reference | [`bp_process_types`](#bp_process_types) | Type |  |

<a id="bp_process_types"></a>
#### `bp_process_types` — BP Process Types

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | O |
| `title` | varchar |  | Наименование |  |
| `example_script` | longtext |  | Пример скрипта |  |

**Табличные части:** `bp_process_type_vars` → `bp_process_type_vars`.`type_id` (Переменные)

**На неё ссылаются:** `bp_process_type_vars.type_id`, `bp_processes.type_id`

<a id="bp_process_var_uicmp"></a>
#### `bp_process_var_uicmp` — Настройка компонента переменной процесса

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `var_id` | reference | [`bp_process_vars`](#bp_process_vars) | Переменная | RO |
| `ui_comp_param_id` | reference | [`ui_comp_params`](#ui_comp_params) | Компонент | RO |
| `value` | varchar |  | Значение |  |

<a id="bp_process_vars"></a>
#### `bp_process_vars` — BP Business Process Variables

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `len` | integer |  | Длина |  |
| `is_input` | boolean |  | Input Variable |  |
| `process_id` | reference | [`bp_processes`](#bp_processes) | Process | RO |
| `entity_link_id` | reference | [`entities`](#entities) | Entity Link |  |
| `code` | varchar |  | Код | RO |
| `title` | varchar |  | Наименование | R |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных | R |
| `is_output` | boolean |  | Output Variable |  |
| `uq` | boolean |  | Уникальный |  |
| `rule_id` | reference | [`entity_attr_update_rules`](#entity_attr_update_rules) | Rule |  |
| `is_array` | boolean |  | Is Array |  |
| `is_rq` | boolean |  | Обязательно |  |
| `ui_width_id` | reference | [`ui_widths`](#ui_widths) | Ширина |  |
| `ui_comp_id` | reference | [`ui_components`](#ui_components) | Компонент |  |
| `ui_ng_if` | text |  | AngularJs IF |  |
| `is_archive` | boolean |  | Архивный |  |
| `process_code` | varchar |  | Код процесса | F |

**На неё ссылаются:** `bp_at_ut_vars.var_id`, `bp_point_datamaps.var_dst`, `bp_point_datamaps.var_src`, `bp_point_datamaps.var_src_out`, `bp_point_sf_output_vars.var_id`, `bp_point_vars.var_id`, `bp_points.actor_var_id`, `bp_points_ui_blocks_n.var_id`, `bp_process_form_vars.var_id`, `bp_process_var_uicmp.var_id`, `bp_processes.wf_id_var_id`, `bp_rule_ca.act_param1_id`, `event_act_bp_ivars.global_var_id`, `filter_su_tr_vars.process_var_id`

<a id="bp_processes"></a>
#### `bp_processes` — Бизнес-процессы

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `diagram` | longtext |  | Диаграмма |  |
| `module_id` | reference | [`modules`](#modules) | Модуль | R |
| `type_id` | reference | [`bp_process_types`](#bp_process_types) | Type | R |
| `action_entity_id` | reference | [`entities`](#entities) | Action Entity |  |
| `action_icon` | varchar |  | Action Icon |  |
| `is_action_single_only` | boolean |  | Только для одиночных записей |  |
| `entity_event_type_id` | reference | [`entity_event_types`](#entity_event_types) | Entity Event Type Id |  |
| `is_active` | boolean |  | Is Active |  |
| `condition_action` | text |  | Условие действия |  |
| `is_event_async` | boolean |  | Is Event Async |  |
| `is_public` | boolean |  | Публичный доступ |  |
| `wf_status_attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут статуса |  |
| `wf_id_var_id` | reference | [`bp_process_vars`](#bp_process_vars) | Переменная ID записи |  |
| `help_html` | longtext |  | Справочная информация |  |
| `svg` | longtext |  | SVG |  |
| `modeler_url` | varchar |  | Моделер | F |
| `is_template` | boolean |  | Является шаблоном |  |
| `icon_value` | varchar |  | Icon Value |  |
| `icon` | varchar |  | Icon |  |
| `button_title` | varchar |  | Название кнопки |  |

**Табличные части:** `bp_process_vars` → `bp_process_vars`.`process_id` (Переменные); `bp_sequence_flows` → `bp_sequence_flows`.`process_id` (Переходы); `bp_process_roles` → `bp_process_roles`.`process_id` (Роли); `bp_points` → `bp_points`.`process_id` (Пункты); `bp_processes_file_example` → `bp_processes_file_example`.`bp_processes_id` (Примеры файлов)

**На неё ссылаются:** `angular_menu.bp_process_id`, `bp_ats.process_id`, `bp_instances.process_id`, `bp_instances_arc.process_id`, `bp_points.on_task_create`, `bp_points.process_id`, `bp_points.subprocess_id`, `bp_process_actors.bp_id`, `bp_process_email_tpls.process_id`, `bp_process_forms.process_id`, `bp_process_roles.process_id`, `bp_process_vars.process_id`, `bp_processes_file_example.bp_processes_id`, `bp_rule_ca.act_bp_process_id`, `bp_sequence_flows.process_id`, `cron_urls.process_id`, `entity_types.gen_process_id`, `event_actions.process_id`, `filter_save_user_triggers.process_id`, `mcp_method.bp_process_id`, `menus.bp_process_id`, `page_menu.bp_process_id`, `report_types.process_id`, `sla_workflow_bp.bp_process_id`, `task_approve_res.bp_process_id`, `task_approve_t_s_c.bp_process_id`, `task_approve_t_s_event.bp_process_id`

<a id="bp_processes_file_example"></a>
#### `bp_processes_file_example` — Примеры файлов

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `bp_processes_id` | reference | [`bp_processes`](#bp_processes) | Бизнес-процессы |  |
| `file_id` | reference | [`files`](#files) | Файл |  |
| `file_url` | varchar |  | File URL | F |
| `file_filename` | varchar |  | Имя файла | F |

<a id="bp_rule"></a>
#### `bp_rule` — Бизнес-правила

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование |  |
| `code` | varchar |  | Код | UO |
| `entity_id` | reference | [`entities`](#entities) | Сущность | R |

**Табличные части:** `bp_rule_ca` → `bp_rule_ca`.`bp_rule_id` (Условия и действия)

**На неё ссылаются:** `bp_rule_ca.bp_rule_id`

<a id="bp_rule_ca"></a>
#### `bp_rule_ca` — Условия и действия

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `bp_rule_id` | reference | [`bp_rule`](#bp_rule) | Бизнес-правила |  |
| `cond_field1` | reference | [`entity_attrs`](#entity_attrs) | Атрибут | R |
| `cond_value1` | integer |  | Условие | R |
| `act_bp_process_id` | reference | [`bp_processes`](#bp_processes) | Действие | R |
| `act_param1_id` | reference | [`bp_process_vars`](#bp_process_vars) | Параметр | R |
| `cond_txt` | longtext |  | Условие | R |
| `act_txt` | longtext |  | Действие |  |

<a id="bp_script_types"></a>
#### `bp_script_types` — BP Script Types

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `bp_points.script_type_id`, `bp_scripts.type_id`

<a id="bp_scripts"></a>
#### `bp_scripts` — BP Scripts

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код |  |
| `title` | varchar |  | Наименование |  |
| `script` | text |  | Script |  |
| `type_id` | reference | [`bp_script_types`](#bp_script_types) | Script Type |  |

**На неё ссылаются:** `bp_point_scripts.script_id`

<a id="bp_sequence_flows"></a>
#### `bp_sequence_flows` — Переходы

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `process_id` | reference | [`bp_processes`](#bp_processes) | Business Process |  |
| `cond` | text |  | Условие |  |
| `is_active` | boolean |  | Is Active |  |
| `is_condition` | boolean |  | Условие? |  |
| `is_auto` | boolean |  | Is Auto |  |

**На неё ссылаются:** `bp_point_sf_output_vars.sf_id`, `bp_point_sfs.sf_id`

<a id="bp_task_actors"></a>
#### `bp_task_actors` — Исполнители задачи бизнес-процесса

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `task_id` | reference | [`bp_tasks`](#bp_tasks) | Task |  |
| `user_id` | reference | [`users`](#users) | User |  |

<a id="bp_task_auto_closes"></a>
#### `bp_task_auto_closes` — Задачи, автоматически закрывают друг друга

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `task_id` | reference | [`bp_tasks`](#bp_tasks) | Task |  |
| `parent_id` | reference | [`bp_tasks`](#bp_tasks) | Parent |  |

<a id="bp_task_start_events"></a>
#### `bp_task_start_events` — События при старте задач

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `script` | longtext |  | Script |  |
| `nn` | integer |  | Порядок |  |
| `is_active` | boolean |  | Активен |  |

<a id="bp_tasks"></a>
#### `bp_tasks` — BP Tasks

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `user_id` | reference | [`users`](#users) | User |  |
| `instance_id` | reference | [`bp_instances`](#bp_instances) | Instance |  |
| `is_open` | boolean |  | Is Open |  |
| `point_id` | reference | [`bp_points`](#bp_points) | Point |  |
| `is_overdue` | boolean |  | Просрочен |  |
| `ntf_overdue_view` | boolean |  | Уведомлен о просрочке просмотра |  |
| `ntf_overdue_cls` | boolean |  | Уведомлен о просрочке закрытия |  |
| `timer_at` | timestamp |  | Срабатывание таймера |  |
| `error_text` | varchar |  | Error Text |  |
| `is_terminated` | boolean |  | Прерван |  |
| `title` | varchar |  | Наименование |  |
| `closed_by` | reference | [`users`](#users) | Кем закрыт |  |
| `code` | varchar |  | Код |  |
| `closed_at` | timestamp |  | Время закрытия |  |

**Табличные части:** `task_actors` → `bp_task_actors`.`task_id` (Актеры)

**На неё ссылаются:** `bp_instances.parent_task_id`, `bp_instances_arc.parent_task_id`, `bp_task_actors.task_id`, `bp_task_auto_closes.parent_id`, `bp_task_auto_closes.task_id`

<a id="bp_tasks_arc"></a>
#### `bp_tasks_arc` — BP Tasks (Архив)

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `closed_at` | timestamp |  | Время закрытия |  |
| `closed_by` | integer | [`users`](#users) (логич.) | Кем закрыт |  |
| `code` | varchar |  | Код |  |
| `error_text` | varchar |  | Error Text |  |
| `instance_id` | integer | [`bp_instances`](#bp_instances) (логич.) | Instance |  |
| `is_open` | boolean |  | Is Open |  |
| `is_overdue` | boolean |  | Просрочен |  |
| `is_terminated` | boolean |  | Прерван |  |
| `ntf_overdue_cls` | boolean |  | Уведомлен о просрочке закрытия |  |
| `ntf_overdue_view` | boolean |  | Уведомлен о просрочке просмотра |  |
| `point_id` | integer | [`bp_points`](#bp_points) (логич.) | Point |  |
| `timer_at` | timestamp |  | Срабатывание таймера |  |
| `title` | varchar |  | Наименование |  |
| `user_id` | integer | [`users`](#users) (логич.) | User |  |

<a id="bp_ut_tpls"></a>
#### `bp_ut_tpls` — Шаблоны UserTasks

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `detail_id` | reference | [`details`](#details) | Деталь |  |
| `template` | text |  | Шаблон |  |
| `angular_template` | longtext |  | Angular Template |  |
| `angular_class` | longtext |  | Angular Class |  |

**На неё ссылаются:** `bp_points.ut_tpl_id`

<a id="bp_wsdls"></a>
#### `bp_wsdls` — BP WSDLs

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `wsdl` | varchar |  | Wsdl URI |  |
| `username` | varchar |  | User name |  |
| `password` | varchar |  | Пароль |  |
| `title` | varchar |  | Наименование |  |

**На неё ссылаются:** `bp_points.wsdl_id`

<a id="brm_rule_cols"></a>
#### `brm_rule_cols` — Условия в правиле

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `rule_id` | reference | [`brm_rules`](#brm_rules) | Правило |  |
| `param_id` | reference | [`brm_rule_params`](#brm_rule_params) | Параметр |  |
| `attr_id` | reference | [`entity_attrs`](#entity_attrs) | Атрибут сущности |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `by_param` | boolean |  | По параметру |  |
| `data_type_entity_id` | reference | [`entities`](#entities) | Сущность |  |

**На неё ссылаются:** `brm_rule_values.col_id`

<a id="brm_rule_params"></a>
#### `brm_rule_params` — Параметры БП

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `rule_id` | reference | [`brm_rules`](#brm_rules) | Правило |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |
| `entity_link_id` | reference | [`entities`](#entities) | Ссылка на сущность |  |

**На неё ссылаются:** `brm_rule_cols.param_id`

<a id="brm_rule_rows"></a>
#### `brm_rule_rows` — Варианты в правилах

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | UO |
| `title` | varchar |  | Наименование |  |
| `rule_id` | reference | [`brm_rules`](#brm_rules) | Правило | R |
| `nn` | integer |  | Порядковый номер |  |
| `decision` | varchar |  | Решение |  |

**На неё ссылаются:** `brm_rule_values.row_id`

<a id="brm_rule_values"></a>
#### `brm_rule_values` — Значения в правилах

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `row_id` | reference | [`brm_rule_rows`](#brm_rule_rows) | Строка |  |
| `col_id` | reference | [`brm_rule_cols`](#brm_rule_cols) | Колонка |  |
| `double_from` | double |  | Значение с |  |
| `double_to` | double |  | Значение по |  |
| `integer_from` | integer |  | Число с |  |
| `integer_to` | integer |  | Число по |  |
| `id_value` | integer |  | Id значения |  |

<a id="brm_rules"></a>
#### `brm_rules` — BRM Rules

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `code` | varchar |  | Код | U |
| `title` | varchar |  | Наименование |  |
| `dscr` | varchar |  | Описание |  |
| `module_id` | reference | [`modules`](#modules) | Модуль |  |
| `data_type_id` | reference | [`data_types`](#data_types) | Тип данных |  |

**На неё ссылаются:** `brm_rule_cols.rule_id`, `brm_rule_params.rule_id`, `brm_rule_rows.rule_id`

<a id="mcp_object"></a>
#### `mcp_object` — Объекты

*модуль `bpms`; тип `reference`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `title` | varchar |  | Наименование | R |
| `code` | varchar |  | Код | RUO |

**Табличные части:** `mcp_object_attr` → `mcp_object_attr`.`mcp_object_id` (Атрибуты)

**На неё ссылаются:** `mcp_method_input.object_id`, `mcp_object_attr.mcp_object_id`, `mcp_object_attr.object_id`

<a id="mcp_object_attr"></a>
#### `mcp_object_attr` — Атрибуты

*модуль `bpms`; тип `table`*

| Поле | Тип | → Ссылка | Описание | Флаги |
|---|---|---|---|---|
| `mcp_object_id` | reference | [`mcp_object`](#mcp_object) | Объекты | R |
| `attr` | varchar |  | Атрибут | R |
| `title` | varchar |  | Наименование | R |
| `code` | varchar |  | code для объекта | RUO |
| `rq` | boolean |  | Обязательный | R |
| `datatype_id` | reference | [`mcp_datatype`](#mcp_datatype) | Тип данных | R |
| `is_array` | boolean |  | Массив |  |
| `object_id` | reference | [`mcp_object`](#mcp_object) | Вложенный объект |  |
