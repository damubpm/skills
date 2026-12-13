---
name: damubpm-development
description: DamuBPM development standards and reusable implementation guidance. Use for designing, implementing, reviewing, debugging, or refactoring DamuBPM backend logic, JIT frontend components, HTML/CSS/JavaScript/Angular UI, Flutter applications, REST APIs, PostgreSQL queries and migrations, and related B-Apps development tasks. Apply the relevant reference files and reuse the bundled frontend CSS asset when producing DamuBPM user interfaces.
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


## QR-коды, картинки PDF, zip (кратко, сборка 2.0.16+)

81. QR в PDF читать так: `PDFImages(path)` → картинки `{obj, width, height, filter, data, err}` (PNG, для DCTDecode — JPEG) → `QRDecode(im.data)` → `{data, text, x, y}`; части склеивать в порядке объектов PDF, ссылки `http(s)://` отделять. Рендер страницы soffice (`draw_png_Export`, 300 dpi) плотные QR (версия 40) не читает — только запасной путь. `PDFImages` принимает путь к файлу: содержимое из хранилища сначала `WriteFile` во `TempDir()`, после работы удалить.
82. `UnzipString(zipData)` → `{name, data}` (лимит 64 МиБ), пара к `ZipString`. Все три функции при ошибке возвращают пустую таблицу, текст и `code ~= 0`; нет QR на картинке — пустой список и `code = 0`. QR, созданные zxing-cpp writer (ECI 899), gozxing не читает — для тестов генерировать QR другой библиотекой (segno).
83. `FileContent(id, user_id[, thumb])` возвращает `filename, contentType, data, err, code` (при ошибке первым идёт nil). Готовый разбор справок eGov — БП `egov_spravka_parse` (модуль `egov`): вход `file_id` или `file_code`, выход `result` (JSON), `xml`.
