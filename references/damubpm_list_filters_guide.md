# Фильтры списков: filter_sets, filter_set_cols, filter_set_dtls

Как устроены фильтры списочных страниц (шаблон `list`), как сервер превращает их в SQL и как добавить свой фильтр: быстрый фильтр-кнопки над списком, фильтр по подзапросу (например «договоры без актов»), фильтр по связанным документам. Проверено на стенде test-helpdesk (декабрь 2026, сборка 2.0.16).

Связанные справочники: `damubpm_query_guide.md` (query, `%filter%`, flt/flteq/fltin), `damubpm_page_generation_guide.md` (генерация страниц), `damubpm_grants_guide.md` (ограничения видимости), `damubpm_gitlab_cicd_yaml.md` (перенос), `damubpm_core_bpms_entities.md` (поля таблиц).

## 1. Таблицы

```
entities ─< filter_sets ─< filter_set_dtls   (как фильтровать: атрибут, тип, подзапрос, запрос вариантов)
                │       └< filter_set_cols   (что видит пользователь: колонка/фильтр, заголовок, порядок)
                │              default_dtl_id → filter_set_dtls
pages.filter_set_id → filter_sets
filter_set_dtl_defrefs (dtl_id) — значения справочника по умолчанию (на стенде почти не используются)
filter_save_users — сохранённые фильтры пользователей («Мои фильтры»), filter_set_users — старые пользовательские наборы
filter_funcs — операторы фильтрации старого конструктора ({{attr}} like …, between …)
```

### filter_sets — набор фильтров

| Поле | Смысл |
|---|---|
| `code` | Ключ переноса. У автоматического набора = код сущности (`its_cli_contract`) |
| `entity_id` | Сущность |
| `is_auto` | 1 — создан платформой вместе с сущностью (таких большинство) |
| `default_order_attr_id`, `default_order_asc` | Сортировка по умолчанию |
| `is_req` | Обязательный |

Табличные части `filter_set_dtls` и `filter_set_cols` — дочерние объекты (`is_child_obj = 1`): выгружаются в том же файле, что и набор, а строки, которых нет в файле, на приёмнике **удаляются**. Перенося набор, вы переносите его целиком.

### filter_set_dtls — детали фильтра

| Поле | Смысл |
|---|---|
| `set_id` | Набор. **Ключ переноса = `set_id` + `entity_attr_id`** |
| `entity_attr_id` | Атрибут сущности. В одном наборе у каждой детали должен быть свой атрибут, иначе при переносе детали затрут друг друга |
| `alias` | Алиас таблицы в query, к которому относится условие. Почти всегда `main`; бывают алиасы join (`i`, `entity_id.module_id`) |
| `data_type_id` | Переопределяет тип атрибута для фильтра (например boolean-атрибут, а фильтр — reference с вариантами) |
| `query_id` | Запрос вариантов для выбора (кнопки или выпадающий список) |
| `entity_link_id` | Сущность-справочник для вариантов, если `query_id` пуст (берётся её `def_sel_query_id`) |
| `by_child_attr` | «По дочернему атрибуту»: условие строится не по колонке, а по `subquery` |
| `subquery` | «Подзапрос»: SQL-условие, которое сервер вставляет в WHERE (раздел 3) |
| `fixed` | «Зафиксировать фильтр»: фильтр показывается в зоне быстрых фильтров над списком и не удаляется пользователем |
| `is_advanced` | Дополнительный фильтр |
| `title`, `code` | Наименование и код (код необязателен, но удобен для поиска) |
| `col_id` | Настройка ширины (`filter_cols`, обычно 1) |
| `lookup_page_id` | Страница выбора |

### filter_set_cols — колонки и фильтры списка

| Поле | Смысл |
|---|---|
| `set_id` + `alias` | **Ключ переноса**. `alias` — имя колонки в результате query списка (у ссылок с `$`: `company_id$`) или произвольное имя фильтра |
| `title` | Заголовок колонки и фильтра |
| `default_dtl_id` | Деталь, по которой фильтруется колонка. Без неё колонка не фильтруется |
| `nn` | Порядок (колонок в таблице и быстрых фильтров) |
| `is_advanced` | 1 — колонка скрыта в таблице (видна в «Колонки») |
| `open_detail`, `open_detail_modal` | Клик по ячейке открывает карточку / в модальном окне |
| `ui_comp_id`, `ui_width`, `export_prefix` | Компонент, ширина, префикс экспорта |
| `def_query_id` | «Запрос для выбора». Шаблон `list` его **не читает** — варианты задавайте в `filter_set_dtls.query_id` |

## 2. Как шаблон `list` строит фильтры

1. При открытии списка шаблон вызывает query `get_filter_cols_by_code` с `param1 = filter_sets.code`. Он возвращает строки `filter_set_cols` и для каждой:
   - `_fixed` = `filter_set_dtls.fixed` детали из `default_dtl_id`;
   - `_data_type_code` = `coalesce(тип детали, тип атрибута)`;
   - `_def_sel_query_code` = `coalesce(dtl.query_id, def_sel_query сущности атрибута, def_sel_query entity_link_id детали)`.
   Порядок — `coalesce(fsc.nn, ea.id)`.
2. Колонки с `_fixed = 1` попадают в **быстрые фильтры** (жёлтая зона над таблицей):
   - есть `_def_sel_query_code` → `p-selectButton` с вариантами `[{name: 'Все', id: null}, ...items]`; подпись — `item.name || item.title`, значение — `item.id`;
   - нет запроса → поле ввода, поиск по Enter (так работает «Поиск по ключевым словам» `full_search`).
3. Остальные фильтры — в заголовках колонок и в панели фильтров (reference — `prime-select-multi` с фасетным запросом, см. `list-facet-filters` в проекте; boolean — переключатель; даты — период; числа — «с … по»).
4. Значение уходит в `QueryOptions` по типу:

| `_data_type_code` | Параметр | В URL query/get |
|---|---|---|
| reference | `fltin[alias] = ['1','2']` | `flt$<alias>$in$=(1,2)` |
| boolean, integer | `flteq[alias]` | `flt$<alias>$eq=1` |
| даты, double/number/serial с диапазоном | `func22[alias]`: «от» и «до» через вертикальную черту | — |
| остальное (строки) | `flt[alias]` | `flt$<alias>$=<текст>` |

   `alias` в ключе — без `$` (шаблон вырезает не-`\w` символы: `company_id$` → `company_id`).
5. Страницу после правки фильтров **перегенерировать не нужно**: колонки читаются при каждом открытии. Нужно только сбросить кеш метаданных (раздел 6).

## 3. Как сервер применяет деталь

`QueryFilterBuild` находит для `flt$<alias>…` колонку набора и её деталь:

- **Обычная деталь** (`by_child_attr` пуст): условие по колонке `<alias детали>.<атрибут>` — `in (…)`, `= ?`, `ilike`, `between`.
- **Деталь с подзапросом** (`by_child_attr = 1`, `subquery`): текст `subquery` вставляется в WHERE **как есть** (`where 1 = 1 and <subquery> and …`). Основная таблица query доступна как `main`, колонку в результате query иметь не нужно.

Подстановка значения в `subquery`:

| Режим фильтра | `?` | `#` |
|---|---|---|
| строка (`flt$x$=текст`) | параметр со значением | заменяется значением как текстом: `main.title ilike '%#%'` |
| eq (`flt$x$eq=1`) | параметр со значением | — |
| in (`flt$x$in$=(1,2)`) | **один** параметр со строкой `(1,2)` | **не подставляется** → `pq: syntax error at or near "#"` |

- `?` в подзапросе должен быть **один** (одно значение фильтра). Для нескольких мест используйте CTE: `with virtualparams as (select ?::text as param1) …` (так сделан `full_search` у its_cli_contract).
- `in ?` / `in (?)` дают `syntax error at or near "$1"`. Для reference (список значений) разбирайте строку сами:

```sql
(<выражение, дающее 1 или 2>)::text
  = any(string_to_array(regexp_replace(?::text, '[^0-9,]', '', 'g'), ','))
```

   Это работает и для `(1,2)`, и для `1` (если тот же фильтр придёт как eq).
- Конструкции вида `role_id in #`, `1 in #` встречаются в старых наборах (`menus`, `bp_instances`, `accounts`) — в шаблоне `list` с `flt$…$in$` они не работают, не копируйте их.
- Значение проходит проверку на SQL-инъекцию (`QueryFilterBuild sql INJECTION EVENT` — например на `[2]`), но в `subquery` значения не склеивайте строкой — только `?`.
- Права (`entity_view_limits`) добавляются к WHERE отдельно; подзапрос их не отменяет.

## 4. Рецепт: быстрый фильтр «Есть / Нет» по связанным документам

Пример — договоры its_cli_contract без актов и без счёт-фактур (патч 362, перенесён на helpdesk.damubpm.com 21.12.2026).

1. **Атрибут-носитель** для ключа детали. Если свободного атрибута нет — формула без физической колонки (`is_formula = 1`, `show_col = 0`), например `has_avr` boolean: `case when exists (select 1 from its_d_avr d where d.its_cli_contract_id = main.id and coalesce(d.in$trash,0) = 0) then 1 else 0 end`. Публиковать сущность не нужно.
2. **Query вариантов** (код уникален вместе с `entity_id`):

```sql
select main.id, main.name, main.name as title from (
  select 1 as id, 'Есть' as name
  union all
  select 2 as id, 'Нет' as name
) main
%filter% order by main.id
```

   Поставьте `no_check_grant = 1`: если у query задан `entity_id`, к нему применяются ограничения видимости сущности, и у пользователя без admin запрос падает (`column main.created_by does not exist`). Id `0` не используйте — пустые и нулевые значения легко теряются по дороге; берите 1 и 2.
3. **Деталь** в набор: `set_id`, `entity_attr_id` = атрибут-носитель, `alias = 'main'`, `by_child_attr = 1`, `fixed = 1`, `data_type_id` = reference, `query_id` = запрос вариантов, `col_id = 1`, `title`, `code`, `subquery`:

```sql
(case when exists (select 1 from its_d_avr d where d.its_cli_contract_id = main.id and coalesce(d.in$trash,0) = 0)
      or exists (select 1 from its_d_avr_in d where d.its_cli_contract_id = main.id and coalesce(d.in$trash,0) = 0)
 then 1 else 2 end)::text = any(string_to_array(regexp_replace(?::text, '[^0-9,]', '', 'g'), ','))
```

4. **Колонка** в набор: `alias` (= код атрибута, без `$`), `title`, `default_dtl_id` = деталь, `nn` (место среди быстрых фильтров), `is_advanced = 1` (значения в таблице нет — колонка только для фильтра), `open_detail = 1`.
5. **Сбросить кеш** (раздел 6) и проверить (раздел 7).
6. **Перенос**: в патч — `entities` (атрибуты), `queries` (варианты), `filter_sets` (детали и колонки внутри). Порядок загрузки deploy_changes.py — сущности, query, затем прочие, поэтому ссылки детали на атрибут и query находятся.

## 5. Другие типовые фильтры

| Задача | Деталь |
|---|---|
| Поиск по нескольким полям одной строкой | Тип строки, `fixed = 1`, без query; `subquery` с CTE `virtualparams` и `ilike concat('%', virtualparams.param1, '%')` |
| Только у записей с условием, переключатель | Тип boolean; `subquery` вида `(case when … then 1 else 0 end) = ?::int` (значение `1`/`0` придёт как eq) |
| По полю связанной таблицы | Тип reference на справочник (`entity_link_id`), `subquery` `main.id in (select … where x.ref_id::text = any(string_to_array(regexp_replace(?::text, '[^0-9,]', '', 'g'), ',')))` |
| Фиксированный фильтр по ссылке на справочник | Обычная деталь атрибута с `fixed = 1` — варианты берутся из `def_sel_query` справочника (так сделаны «Организация», «Тип договора», «Статус» у договоров) |

## 6. Кеш

Наборы, детали и колонки кешируются (`pkg/cache`). После изменения SQL-ом из `lua_exec` / `SqlExec` фильтр работает по старому тексту. Сбросить: любой вызов MCP `db_execute_sql` (например `select 1`) — он чистит кеш после выполнения. Признак старого кеша: ошибка в логе с текстом подзапроса, который вы уже поменяли.

## 7. Проверка без браузера

```lua
local c, rows, err = QueryWithCount("?code=its_cli_contract&flt$has_avr$in$=(2)&page=1&perpage=1", user_id)
```

- Строка URL начинается с `?code=` — без него `QueryWithCount` отвечает `<QuerySeter> no row found`.
- Проверяйте, что «Есть» + «Нет» = всего, сочетание с другими фильтрами (`&flt$type_id$in$=(2)`, `&flt$full_search$=…`) и запуск под пользователем без admin.
- Полный SQL ошибки — в журнале (`app_journal_logs`): строка `error on QueryByUrl` содержит WHERE с подставленным подзапросом.
- Что придёт в шаблон: `QueryWithCount("?code=get_filter_cols_by_code&param1=<набор>&page=1&perpage=200", 1)` — смотреть `_fixed`, `_data_type_code`, `_def_sel_query_code`.

## 8. Ошибки

| Симптом | Причина |
|---|---|
| `syntax error at or near "#"` | `#` в подзапросе для фильтра-списка (in) |
| `syntax error at or near "$1"` | `in ?` / `in (?)` для фильтра-списка — разбирать строку `(1,2)` через `string_to_array` |
| Правка подзапроса не действует | Кеш — сбросить через `db_execute_sql` |
| Кнопки быстрого фильтра не появились | Нет `fixed = 1` у детали из `default_dtl_id`, нет `default_dtl_id` у колонки, или query вариантов падает (часто — права) |
| У не-admin варианты пустые | Query вариантов с `entity_id` без `no_check_grant = 1` |
| После переноса пропали чужие фильтры на проде | Набор переносится целиком; детали и колонки, которых нет на источнике, удаляются |
| Две детали затёрли друг друга при переносе | Одинаковый `entity_attr_id` в одном наборе |
| Колонка фильтра в таблице пустая | Поля нет в query списка — держать `is_advanced = 1` или добавить формулу в query |
