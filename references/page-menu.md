# Меню на странице (page_menuview): page_menu и page_menu_role

## 1. Страница page_menuview

| Что | Значение |
|---|---|
| Страница | `pages` id 12197, code `page_menuview`, `is_auto = 0`, url `/settings/page_menuview/{id}`, сущность `page_menu` |
| Разметка и логика | блок `pages_ui_blocks` 3280 (ссылка на него видна admin в правом верхнем углу страницы) |
| Как открывается | пункт бокового меню `angular_menu` с `url = page_menuview/code=<angular_menu.code>` |
| Данные | `ngOnInit` разбирает `param1` вида `code=<angular_menu.code>` и вызывает query `page_menu_by_angular_menu_code&preparam1=<code>&orderBy=nn&page=1&perpage=1000` |

Query `page_menu_by_angular_menu_code` (id 18391) возвращает разделы этой страницы (`angular_menu_id` = id пункта бокового меню с этим кодом) и их пункты (`parent_id` — один из этих разделов). Сортировка — по `nn`, пустые значения в конце. Ссылка пункта вычисляется так: `coalesce('its_kb_pageview/' || its_kb_page_id, pages.code, url)`. Код процесса берётся из `bp_process_id$code`, иконка — `coalesce(svg_url, icon_value)`.

### Что выводится
- **Два уровня.** Раздел — запись без `parent_id`: карточка с заголовком и svg-иконкой (`svg_url`). Внутри — пункты, у которых `parent_id` указывает на раздел. Пункты третьего уровня не выводятся.
- **Плитка-ссылка** (если после coalesce есть url): `routerLink = '/' + url`. Картинка — `icon_value`, то есть `svg_url`, если он задан. CSS-класс `icon` у таких плиток не выводится (в шаблоне закомментирован).
- **Плитка-процесс** (есть `bp_process_id`): по клику вызывается `appComponent.bpRun(code, {})`. Иконка — `svg_url`, иначе `icon_value`, иначе класс `icon` (по умолчанию `dm dm-doc`).
- Пункт без ссылки и без процесса не выводится. Если заданы и ссылка, и процесс, выводятся две плитки.
- **Для admin** есть кнопки «Добавить раздел» и «+» у раздела. Метод `addMenuItem` открывает `/page_menudetails/0` с параметрами `df_nn` (максимальный nn соседей + 10), `df_parent_id` или `df_angular_menu_id`.

## 2. Сущности

### page_menu (id 3225, «Меню на странице»)
| Колонка | Тип | Назначение |
|---|---|---|
| id | serial | |
| code | varchar | ключ переноса (`is_object = 1`), уникальный индекс `page_menu_code_uindex` по `lower(code)`. В существующих данных code = id |
| title | varchar | наименование (переводится через `translate`) |
| nn | integer | порядок |
| parent_id | → page_menu | раздел, в который входит пункт |
| angular_menu_id | → angular_menu | страница-меню, к которой относится раздел |
| page_id | → pages | цель: страница (ссылка `/<pages.code>`) |
| url | varchar | цель: url внутри приложения без ведущего `/` |
| bp_process_id | → bp_processes | цель: запуск бизнес-процесса |
| its_kb_page_id | → its_kb_page | цель: страница базы знаний (`/its_kb_pageview/<id>`) |
| svg_url | varchar | svg-иконка, обычно `../restapi/getfile?code=CUST-…`. Это файлы `page-menu-<id>.svg` в папке `CUST` («Custom Files») |
| icon / icon_value | varchar | CSS-класс иконки / url картинки |
| roles | longtext | вычисляется только в query списка (`string_agg` ролей); колонки в таблице нет |
| created_by, created_at, updated_at | | триггеры `page_menu$updated_at`, `page_menu_trg$log_rows` |

Правила заполнения:
- **Раздел:** без `parent_id`, с `angular_menu_id`, без цели.
- **Пункт:** `parent_id` указывает на раздел, ровно одна цель (`page_id`, `url`, `bp_process_id` или `its_kb_page_id`).

### page_menu_role (id 3367, «Меню доступно следующим ролям»)
| Колонка | Тип | Назначение |
|---|---|---|
| id | serial | |
| page_menu_id | → page_menu | пункт или раздел (`rule_id = 2`, каскад) |
| role_id | → roles | роль, обязательный |
| code | varchar(250) | ключ переноса (attr 44298, `is_object = 1`, `uq = 1`) |

Это табличная часть `page_menu_role` (id 806) сущности page_menu. `is_child_obj` у неё не включён.

`code` добавлен 02.12.2026:
- в существующих строках заполнен значением `id`;
- триггер `page_menu_role$code_default` (функция `page_menu_role_code_default`, срабатывает before insert и update of code) записывает `code = id`, если код пустой;
- уникальный индекс `page_menu_role_code_uindex` по `lower(code)`.

## 3. Доступ по ролям
- Ограничение просмотра `entity_view_limits` 4267 «Доступные пункты меню»: `exists (select 1 from page_menu_role mr join user_roles ur on ur.role_id = mr.role_id where mr.page_menu_id = main.id and ur.user_id = :user_id)`.
- Ограничение действует только через `entity_grants` роли на page_menu с `is_list_view = 1` и `view_limit_id = 4267`. Роль с грантом без ограничения видит все пункты. admin видит всё.
- **Если у page_menu нет ни одного гранта, страницы-меню видит только admin:** у остальных пользователей query возвращает 0 строк.
- Пункт выводится, только если пользователь видит и пункт, и его раздел. Поэтому роль пункта должна быть назначена и разделу.
