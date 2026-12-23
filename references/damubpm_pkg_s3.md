# pkg/s3

Lua-модуль для работы с S3-хранилищем (MinIO, AWS S3 и совместимые): бакеты, файлы, версии, права, временные ссылки, пользователи и политики MinIO. Здесь же заготовка REST-сервиса для админ-панели.

68 функций (пакет `pkg/s3` в `kz.bapps/damu`). Бакеты и объекты — со сборки 2.0.19, пользователи и политики MinIO (`s3.admin…`) — с 2.0.20. Проверить сборку: `VersionNum() >= 2020`, отдельную функцию — `s3.adminListUsers ~= nil`.

**Инициализация:** `local s3 = require("pkg/s3")`

## Подключение

Первые четыре параметра у всех функций одинаковые:

```lua
result, err, code = s3.<функция>(endpoint, accessKeyId, secretAccessKey, useSSL, ...)
```

| Параметр | Значение |
|---|---|
| `endpoint` | Адрес без `https://`: `minio.example.com:9000`, `s3.amazonaws.com` |
| `accessKeyId`, `secretAccessKey` | Ключи. Если значение начинается с `DAMU_S3`, это имя переменной окружения: функция возьмёт ключ из неё |
| `useSSL` | HTTPS. Понимает `true`/`false`, `1`/`0` и `"1"`/`"0"` |

Подключения хранятся в справочнике `s3bucket`, читать их удобно так:

```lua
local s3 = require("pkg/s3")

local rows = SqlQueryRows(
  "select endpoint, access_key_id, secret_access_key, bucket, usessl from s3bucket where code = ?", "main")
local conn = rows[1]

local function call(fn, ...)
  return fn(conn.endpoint, conn.access_key_id, conn.secret_access_key, conn.usessl, ...)
end

local page, err, code = call(s3.listObjectsPage, conn.bucket, "2026/", {maxKeys = 50})
```

### Сертификат

Модуль проверяет сертификат сервера S3. Если он самоподписанный, вызов вернёт `x509: certificate signed by unknown authority`. Правильное решение — добавить корневой сертификат в систему, для тестового стенда — переменная `DAMU_S3_INSECURE_SKIP_VERIFY=1`.

### Отличия от глобальных функций

В платформе есть и три глобальные функции: `S3GetObject`, `S3ListObjects`, `S3UploadObject`. Они не изменились, старые скрипты работают. В новом коде берите `getObject`, `listObjects` и `uploadObject` из модуля: порядок параметров тот же, но поведение другое.

| | Глобальные `S3…` | Модуль `pkg/s3` |
|---|---|---|
| Ключи `DAMU_S3…` из окружения | не подставляются | подставляются |
| `useSSL` из БД | `0` считается истиной, передавайте `usessl == 1` | `0` — это `false` |
| Сертификат | не проверяется | проверяется |
| Пустой список | `nil` и `code = 0` | пустой массив |

## Общие опции

Последним параметром любой функции можно передать таблицу опций. Кроме своих опций функции, в ней работают общие:

| Опция | Что делает |
|---|---|
| `timeout` | Ограничение на весь вызов, секунд. По умолчанию 60. Для передачи файлов, копирования, массового удаления и `s3.bucketStats` ограничения нет |
| `region` | Регион. Если задан, функция не запрашивает его у сервера |
| `pathStyle` | `true` — адреса вида `host/bucket`, а не `bucket.host` |
| `sessionToken` | Токен временных ключей STS |
| `maxRetries` | Число попыток при сетевой ошибке. По умолчанию 3 |

Неизвестная опция — ошибка с кодом 1. Так опечатка `version_id` вместо `versionId` не приведёт к удалению не той версии.

## Результат и ошибки

Функции возвращают три значения: результат, текст ошибки, код.

| `code` | Что случилось |
|---|---|
| 0 | Успех, `err` — пустая строка |
| 1 | Неверные параметры, запрос не отправлен |
| 2 | Не удалось создать клиента: например, в `endpoint` указан `https://` |
| 3 | Запрос не выполнен: ошибка S3, сети или локального файла |

Код ошибки S3 стоит в конце текста в квадратных скобках:

```lua
local stat, err, code = call(s3.statObject, conn.bucket, "2026/report.pdf")
if code ~= 0 and StrContains(err, "[NoSuchKey]") then
  print("файла нет")
end
```

Частые коды: `NoSuchKey`, `NoSuchBucket`, `AccessDenied`, `BucketNotEmpty`, `BucketAlreadyOwnedByYou`, `SignatureDoesNotMatch`, `NotImplemented` (сервер не поддерживает операцию).

Функции `s3.get…`, которые читают настройки, при отсутствии настройки возвращают пустое значение, а не ошибку.

## Функции

Подробное описание с примерами — в справочнике в конце страницы.

| Раздел | Функции |
|---|---|
| Бакеты | [`listBuckets`](#listbuckets), [`bucketExists`](#bucketexists), [`makeBucket`](#makebucket), [`removeBucket`](#removebucket), [`getBucketLocation`](#getbucketlocation), [`bucketStats`](#bucketstats) |
| Настройки бакета | [`getBucketVersioning`](#getbucketversioning), [`setBucketVersioning`](#setbucketversioning), [`getBucketPolicy`](#getbucketpolicy), [`setBucketPolicy`](#setbucketpolicy), [`removeBucketPolicy`](#removebucketpolicy), [`getBucketTagging`](#getbuckettagging), [`setBucketTagging`](#setbuckettagging), [`removeBucketTagging`](#removebuckettagging), [`getBucketLifecycle`](#getbucketlifecycle), [`setBucketLifecycle`](#setbucketlifecycle), [`removeBucketLifecycle`](#removebucketlifecycle), [`getBucketEncryption`](#getbucketencryption), [`setBucketEncryption`](#setbucketencryption), [`removeBucketEncryption`](#removebucketencryption), [`getBucketCors`](#getbucketcors), [`setBucketCors`](#setbucketcors), [`removeBucketCors`](#removebucketcors), [`getBucketNotification`](#getbucketnotification), [`setBucketNotification`](#setbucketnotification), [`removeBucketNotification`](#removebucketnotification), [`getBucketReplication`](#getbucketreplication), [`setBucketReplication`](#setbucketreplication), [`removeBucketReplication`](#removebucketreplication), [`getBucketObjectLock`](#getbucketobjectlock), [`setBucketObjectLock`](#setbucketobjectlock) |
| Объекты | [`listObjectsPage`](#listobjectspage), [`listObjects`](#listobjects), [`listObjectVersions`](#listobjectversions), [`statObject`](#statobject), [`putObject`](#putobject), [`uploadObject`](#uploadobject), [`downloadObject`](#downloadobject), [`getObject`](#getobject), [`getObjectRange`](#getobjectrange), [`copyObject`](#copyobject), [`moveObject`](#moveobject), [`removeObject`](#removeobject), [`removeObjects`](#removeobjects), [`removePrefix`](#removeprefix) |
| Теги, права и блокировка объекта | [`getObjectTagging`](#getobjecttagging), [`setObjectTagging`](#setobjecttagging), [`removeObjectTagging`](#removeobjecttagging), [`getObjectACL`](#getobjectacl), [`getObjectRetention`](#getobjectretention), [`setObjectRetention`](#setobjectretention), [`getObjectLegalHold`](#getobjectlegalhold), [`setObjectLegalHold`](#setobjectlegalhold) |
| Временные ссылки | [`presignedGetObject`](#presignedgetobject), [`presignedPutObject`](#presignedputobject), [`presignedPostPolicy`](#presignedpostpolicy) |
| Незавершённые загрузки | [`listIncompleteUploads`](#listincompleteuploads), [`removeIncompleteUpload`](#removeincompleteupload) |
| Пользователи MinIO | [`adminListUsers`](#adminlistusers), [`adminGetUser`](#admingetuser), [`adminAddUser`](#adminadduser), [`adminSetUserSecret`](#adminsetusersecret), [`adminSetUserStatus`](#adminsetuserstatus), [`adminSetUserPolicies`](#adminsetuserpolicies), [`adminRemoveUser`](#adminremoveuser) |
| Политики MinIO | [`adminListPolicies`](#adminlistpolicies), [`adminSetPolicy`](#adminsetpolicy), [`adminRemovePolicy`](#adminremovepolicy) |

## Списки и таблицы

- Массивы в результатах уже помечены `array()`: их можно сразу отдавать через `output` или `JsonToString`.
- В параметрах списки можно передавать и обычной таблицей `{"a", "b"}`, и через `array({...})`.
- `s3.set…` заменяет настройку целиком. Чтобы изменить одно правило: прочитать, поправить, записать всё обратно.
- Пустой список в `s3.set…` — ошибка. Для удаления настройки есть `s3.remove…`.
- Даты в результатах — строки RFC3339 в UTC: `2026-12-24T10:00:00Z`.

## Заготовка REST-сервиса для админ-панели

Сервис `s3_admin`, метод POST, `only_auth = 1`. Тело запроса: `{"action": "...", "connection": "<код s3bucket>", "data": {...}}`.

```lua
local s3 = require("pkg/s3")

local function fail(status, text)
  http_response_code = status
  output = {success = false, error = text}
end

local admin = SqlQueryRows([[
  select 1 as ok from user_roles ur
  join roles r on r.id = ur.role_id
  where ur.user_id = nullif(?, '')::bigint and r.code = 'admin'
]], tostring(request.user_id or ""))
if type(admin) ~= "table" or #admin == 0 then
  return fail(403, "Нет доступа")
end

local input = request.input or {}
local data = input.data or {}

if input.action == "connections" then
  local rows, err, code = SqlQueryRows("select code, title, endpoint, bucket from s3bucket order by title")
  if code ~= 0 then return fail(500, err) end
  output = {success = true, data = rows}
  return
end

local rows, err, code = SqlQueryRows(
  "select endpoint, access_key_id, secret_access_key, bucket, usessl from s3bucket where code = ?",
  input.connection or "")
if code ~= 0 then return fail(500, err) end
if #rows == 0 then return fail(404, "Подключение не найдено") end
local conn = rows[1]
local bucket = conn.bucket

local function call(fn, ...)
  return fn(conn.endpoint, conn.access_key_id, conn.secret_access_key, conn.usessl, ...)
end

local actions = {
  list = function()
    return call(s3.listObjectsPage, bucket, data.prefix or "", {maxKeys = 100, token = data.token})
  end,
  stat = function()
    return call(s3.statObject, bucket, data.name)
  end,
  versions = function()
    return call(s3.listObjectVersions, bucket, data.name, {exact = true})
  end,
  mkdir = function()
    return call(s3.putObject, bucket, data.name, "")
  end,
  rename = function()
    return call(s3.moveObject, bucket, data.name, bucket, data.new_name)
  end,
  remove = function()
    return call(s3.removeObjects, bucket, data.names)
  end,
  download = function()
    return call(s3.presignedGetObject, bucket, data.name, {expires = 300, fileName = data.file_name})
  end,
  upload = function()
    return call(s3.presignedPostPolicy, bucket, data.name, {expires = 600, maxSize = 100 * 1024 * 1024})
  end
}

local action = actions[input.action or ""]
if not action then return fail(400, "Неизвестное действие") end

local result, callErr, callCode = action()
if callCode ~= 0 then
  WriteLog("s3_admin " .. input.action .. ": " .. callErr)
  return fail(callCode == 1 and 400 or 502, callErr)
end
output = {success = true, data = result}
```

Что важно в этой заготовке:

- Ключи S3 не уходят в браузер: он передаёт только код подключения.
- Доступ проверяется по роли на сервере. Замените `admin` на свою роль.
- Имя новой папки страница передаёт с `/` на конце.
- Для просмотра и удаления бакетов добавьте действия с `s3.listBuckets`, `s3.getBucketPolicy`, `s3.removeBucket` по тому же образцу.

Вызов со страницы:

```javascript
this.dbQueryService.restapiPost('s3_admin', {
  action: 'list', connection: 'main', data: { prefix: this.prefix, token: this.token }
}, true).pipe(first()).subscribe(res => {
  this.folders = res.data.prefixes;
  this.files = res.data.objects;
  this.nextToken = res.data.isTruncated ? res.data.nextToken : null;
});
```

### Какие функции нужны экранам

| Экран | Функции |
|---|---|
| Список бакетов | `s3.listBuckets`, `s3.makeBucket`, `s3.removeBucket`, `s3.bucketStats` |
| Проводник | `s3.listObjectsPage`, `s3.putObject` (папка), `s3.moveObject`, `s3.removeObjects`, `s3.removePrefix` |
| Карточка файла | `s3.statObject`, `s3.listObjectVersions`, `s3.getObjectTagging`, `s3.setObjectTagging`, `s3.presignedGetObject` |
| Настройки бакета | `s3.getBucketVersioning`, `s3.getBucketPolicy`, `s3.getBucketLifecycle`, `s3.getBucketEncryption`, `s3.getBucketCors` и парные `s3.set…` |
| Пользователи MinIO | `s3.adminListUsers`, `s3.adminListPolicies`, `s3.adminAddUser`, `s3.adminSetUserSecret`, `s3.adminSetUserStatus`, `s3.adminSetUserPolicies`, `s3.adminRemoveUser` |
| Обслуживание | `s3.listIncompleteUploads`, `s3.removeIncompleteUpload`, `s3.bucketStats` в кроне |

### Загрузка из браузера напрямую в S3

Файл идёт сразу в S3, минуя сервер DamuBPM:

```javascript
const form = new FormData();
Object.keys(post.fields).forEach(k => form.append(k, post.fields[k]));
form.append('file', file);
fetch(post.url, { method: 'POST', body: form });
```

`post` — результат `s3.presignedPostPolicy`. Нужны два условия:

- адрес `endpoint` доступен из браузера пользователя: подпись привязана к адресу, заменить его в готовой ссылке нельзя;
- на S3 разрешён CORS для адреса портала.

Если внутренний и внешний адреса S3 разные, для ссылок передавайте внешний `endpoint` и опцию `region`: тогда серверу не нужно самому обращаться по внешнему адресу.

## Пользователи и политики MinIO

Функции `s3.admin…` (сборка 2.0.20+) управляют учётными записями самого сервера MinIO: с ними к хранилищу подключаются программы. `accessKey` — логин, `secretKey` — пароль, политика — именованный набор прав.

Они работают через MinIO Admin API, поэтому:

- сервер должен быть MinIO. Amazon S3, Ceph и другие хранилища этот API не поддерживают, ответ — `[AdminAPIUnavailable]`;
- ключу подключения нужны права администратора: политика `consoleAdmin` или действия `admin:ListUsers`, `admin:GetUser`, `admin:CreateUser`, `admin:DeleteUser`, `admin:EnableUser`, `admin:DisableUser`, `admin:ListUserPolicies`, `admin:CreatePolicy`, `admin:DeletePolicy`, `admin:AttachUserOrGroupPolicy`. Иначе — `[AccessDenied]`;
- прокси перед MinIO должен пропускать путь `/minio/admin/`.

Секретный ключ уходит на сервер в зашифрованном теле запроса, даже по HTTP. Получить его обратно нельзя: MinIO его не отдаёт, функции не возвращают.

| Код в `err` | Что случилось |
|---|---|
| `[UserAlreadyExists]` | Пользователь с таким `accessKey` уже есть |
| `[XMinioAdminNoSuchUser]` | Пользователя нет |
| `[XMinioAdminNoSuchPolicy]` | Политики с таким именем нет |
| `[AccessDenied]` | У ключа подключения нет прав администратора |
| `[AdminAPIUnavailable]` | Это не MinIO, или путь `/minio/admin/` закрыт прокси |
| `[XMinioAdminVersionMismatch]` | Версия MinIO не знает такой запрос |

### Пользователь с доступом к одному бакету

Политики MinIO пишутся как в AWS IAM, но без `Principal`:

```lua
local name = "app-documents-read"
local ok, err, code = call(s3.adminSetPolicy, name, {
  Version = "2012-10-17",
  Statement = array({
    {Effect = "Allow", Action = array({"s3:GetBucketLocation", "s3:ListBucket"}), Resource = array({"arn:aws:s3:::documents"})},
    {Effect = "Allow", Action = array({"s3:GetObject"}), Resource = array({"arn:aws:s3:::documents/*"})}
  })
})
if code ~= 0 then error(err) end

ok, err, code = call(s3.adminAddUser, "report-bot", secret, {policies = {name}})
```

Готовые политики MinIO: `consoleAdmin` — всё, `readwrite` — чтение и запись во всех бакетах, `readonly` — чтение файлов без просмотра списка, `writeonly` — только загрузка, `diagnostics` — диагностика сервера.

### Что проверять в своём сервисе

- Не давайте менять, блокировать и удалять ключ, через который работает само подключение: `s3bucket.access_key_id`, а если он начинается с `DAMU_S3` — значение этой переменной из `os.getenv`.
- Перед сменой ключа, блокировкой и удалением ищите тот же ключ в других записях `s3bucket` с тем же `endpoint`: эти подключения перестанут работать.
- Не пишите `secretKey` в журнал и в БД. Покажите его один раз сразу после создания.

## Подводные камни

- **Файлы платформы.** Загруженные через DamuBPM файлы записаны в таблице `files` (`s3bucket_id`, `filepath`). Если удалить или переименовать объект в S3, запись останется, а `getfile` вернёт ошибку. Перед удалением проверяйте: `select id, filename from files where s3bucket_id = ? and coalesce(nullif(filepath, ''), code) = ?`.
- **Удаление в бакете с версиями** ставит маркер, место не освобождается. Полное удаление — `versionId` или `s3.removePrefix` с `versions = true`.
- **Папок в S3 нет**, есть общее начало ключа. Папка исчезает вместе с последним файлом, если не создан пустой объект `папка/`. Такой объект виден в списке самой папки: пропускайте его, когда `name == prefix`.
- **Переименование папки** — это `s3.moveObject` для каждого файла. Для больших папок запускайте процессом с `pkg/bp_progress`.
- **Большие файлы** не читайте через `s3.getObject`: содержимое целиком попадёт в память. Используйте `s3.downloadObject` или временную ссылку.
- **Временную ссылку нельзя отозвать.** Она действует до конца срока, поэтому ставьте небольшой `expires`.

## Чего нет

- Группы, сервисные ключи (service accounts), квоты и состояние сервера MinIO. Из Admin API есть только пользователи и политики.
- Изменение ACL объекта: используйте политику бакета.
- S3 Select, восстановление из Glacier, подписка на события в реальном времени.

## Справочник: бакеты

### listBuckets

Возвращает список бакетов, доступных ключу.

```lua
buckets, err, code = s3.listBuckets(endpoint, accessKeyId, secretAccessKey, useSSL, options?)
```

**Результат** `buckets` (table\|nil): Список `{name, creationDate}`.

```lua
local buckets, err, code = s3.listBuckets("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true)
if code ~= 0 then
  print(err)
else
  for _, b in ipairs(buckets) do print(b.name, b.creationDate) end
end
```

### bucketExists

Проверяет, существует ли бакет.

```lua
exists, err, code = s3.bucketExists(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `exists` (boolean\|nil): `true`, если бакет есть.

```lua
local exists, err, code = s3.bucketExists("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print(exists)
end
```

### makeBucket

Создаёт бакет.

```lua
ok, err, code = s3.makeBucket(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| опция `objectLocking` | boolean | Включить Object Lock. Включается только при создании. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Имя: 3–63 символа, строчные латинские буквы, цифры, точка и дефис. Регион нового бакета задаёт общий параметр `region`.

```lua
local ok, err, code = s3.makeBucket("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "new-bucket")
if code ~= 0 then
  print(err)
else
  print("создан")
end
```

### removeBucket

Удаляет бакет. Непустой бакет S3 не удаляет: ошибка `[BucketNotEmpty]`.

```lua
ok, err, code = s3.removeBucket(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| опция `force` | boolean | Удалить вместе со всеми объектами и версиями. Только MinIO. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> `force = true` удаляет данные без возможности восстановления. Перед вызовом запрашивайте подтверждение пользователя.

```lua
local ok, err, code = s3.removeBucket("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "old-bucket")
if code ~= 0 then
  print(err)
else
  print("удалён")
end
```

### getBucketLocation

Возвращает регион бакета.

```lua
region, err, code = s3.getBucketLocation(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `region` (string\|nil): Регион, например `us-east-1`.

```lua
local region, err, code = s3.getBucketLocation("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print(region)
end
```

### bucketStats

Считает количество и общий размер объектов бакета или папки.

```lua
stats, err, code = s3.bucketStats(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, prefix, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `prefix` | string\|nil | Начало ключа. `""` или `nil` — весь бакет. |
| опция `versions` | boolean | Учитывать все версии. |

**Результат** `stats` (table\|nil): `{objects, size, lastModified}`; с `versions` ещё `deleteMarkers`.

> Обходит все объекты, по 1000 за запрос. Для больших бакетов считайте в кроне и сохраняйте результат в таблицу.

```lua
local stats, err, code = s3.bucketStats("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/")
if code ~= 0 then
  print(err)
else
  print(stats.objects, stats.size)
end
```

## Справочник: настройки бакета

### getBucketVersioning

Возвращает состояние версионирования.

```lua
versioning, err, code = s3.getBucketVersioning(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `versioning` (table\|nil): `{enabled, status, mfaDelete, excludedPrefixes, excludeFolders}`. `status`: `Enabled`, `Suspended` или `""` (не включалось).

```lua
local versioning, err, code = s3.getBucketVersioning("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print(versioning.enabled, versioning.status)
end
```

### setBucketVersioning

Включает или приостанавливает версионирование.

```lua
ok, err, code = s3.setBucketVersioning(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, status, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `status` | boolean\|string | `true`/`"Enabled"` или `false`/`"Suspended"`. |
| опция `excludedPrefixes` | array | Папки без версий. Только MinIO. |
| опция `excludeFolders` | boolean | Не хранить версии папок. Только MinIO. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.setBucketVersioning("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", true)
if code ~= 0 then
  print(err)
else
  print("включено")
end
```

### getBucketPolicy

Возвращает политику доступа.

```lua
policy, err, code = s3.getBucketPolicy(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `policy` (string\|nil): JSON политики; `""`, если политики нет.

```lua
local policy, err, code = s3.getBucketPolicy("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print(policy)
end
```

### setBucketPolicy

Задаёт политику доступа.

```lua
ok, err, code = s3.setBucketPolicy(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, policy, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `policy` | string\|table | JSON или таблица в формате политики AWS. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> `Principal = {AWS = {"*"}}` открывает объекты всем без авторизации.

```lua
local ok, err, code = s3.setBucketPolicy("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", {
  Version = "2012-10-17",
  Statement = array({{
    Effect = "Allow",
    Principal = {AWS = array({"*"})},
    Action = array({"s3:GetObject"}),
    Resource = array({"arn:aws:s3:::documents/public/*"})
  }})
})
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

### removeBucketPolicy

Удаляет политику доступа.

```lua
ok, err, code = s3.removeBucketPolicy(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.removeBucketPolicy("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print("удалено")
end
```

### getBucketTagging

Возвращает теги бакета.

```lua
tags, err, code = s3.getBucketTagging(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `tags` (table\|nil): `{ключ = "значение"}`; пустая таблица, если тегов нет.

```lua
local tags, err, code = s3.getBucketTagging("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  for k, v in pairs(tags) do print(k, v) end
end
```

### setBucketTagging

Заменяет все теги бакета.

```lua
ok, err, code = s3.setBucketTagging(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, tags, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `tags` | table | `{ключ = "значение"}`. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.setBucketTagging("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", {project = "damu", owner = "it"})
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

### removeBucketTagging

Удаляет теги бакета.

```lua
ok, err, code = s3.removeBucketTagging(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.removeBucketTagging("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print("удалено")
end
```

### getBucketLifecycle

Возвращает правила жизненного цикла.

```lua
config, err, code = s3.getBucketLifecycle(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `config` (table\|nil): `{Rules = {...}}`; пустой список, если правил нет.

```lua
local config, err, code = s3.getBucketLifecycle("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  for _, r in ipairs(config.Rules) do print(r.ID, r.Status) end
end
```

### setBucketLifecycle

Заменяет все правила жизненного цикла: автоудаление, перенос в другой класс хранения, очистка старых версий.

```lua
ok, err, code = s3.setBucketLifecycle(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, config, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `config` | table | `{Rules = {...}}` или сразу список правил. Имена полей как в AWS: `ID`, `Status`, `Filter`, `Expiration`, `Transition`, `NoncurrentVersionExpiration`, `AbortIncompleteMultipartUpload`. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Чтобы изменить одно правило, прочитайте конфигурацию, поправьте её и сохраните целиком. Неизвестное поле — ошибка с кодом 1.

```lua
local ok, err, code = s3.setBucketLifecycle("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", {Rules = array({
  {ID = "tmp-7d", Status = "Enabled", Filter = {Prefix = "tmp/"}, Expiration = {Days = 7}},
  {ID = "old-versions", Status = "Enabled", NoncurrentVersionExpiration = {NoncurrentDays = 30}}
})})
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

### removeBucketLifecycle

Удаляет все правила жизненного цикла.

```lua
ok, err, code = s3.removeBucketLifecycle(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.removeBucketLifecycle("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print("удалено")
end
```

### getBucketEncryption

Возвращает шифрование бакета по умолчанию.

```lua
encryption, err, code = s3.getBucketEncryption(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `encryption` (table\|nil): `{algorithm, kmsKeyId}`; пустая таблица, если не задано.

```lua
local encryption, err, code = s3.getBucketEncryption("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print(encryption.algorithm)
end
```

### setBucketEncryption

Задаёт шифрование бакета по умолчанию.

```lua
ok, err, code = s3.setBucketEncryption(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, algorithm, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `algorithm` | string | `AES256` или `aws:kms`. |
| опция `kmsKeyId` | string | Ключ KMS для `aws:kms`. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.setBucketEncryption("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "AES256")
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

### removeBucketEncryption

Убирает шифрование по умолчанию.

```lua
ok, err, code = s3.removeBucketEncryption(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.removeBucketEncryption("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print("удалено")
end
```

### getBucketCors

Возвращает правила CORS.

```lua
rules, err, code = s3.getBucketCors(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `rules` (table\|nil): Список `{id, allowedOrigins, allowedMethods, allowedHeaders, exposeHeaders, maxAgeSeconds}`.

```lua
local rules, err, code = s3.getBucketCors("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print(#rules)
end
```

### setBucketCors

Заменяет правила CORS. Нужны для загрузки и чтения из браузера по временным ссылкам.

```lua
ok, err, code = s3.setBucketCors(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, rules, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `rules` | array | Список правил; `allowedOrigins` и `allowedMethods` обязательны. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> MinIO не поддерживает CORS на уровне бакета (ответ `[NotImplemented]`): там CORS задаётся настройкой сервера.

```lua
local ok, err, code = s3.setBucketCors("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", array({{
  allowedOrigins = array({"https://portal.example.com"}),
  allowedMethods = array({"GET", "PUT", "POST"}),
  allowedHeaders = array({"*"}),
  exposeHeaders = array({"ETag"}),
  maxAgeSeconds = 3600
}}))
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

### removeBucketCors

Удаляет правила CORS.

```lua
ok, err, code = s3.removeBucketCors(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.removeBucketCors("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print("удалено")
end
```

### getBucketNotification

Возвращает правила уведомлений о событиях.

```lua
rules, err, code = s3.getBucketNotification(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `rules` (table\|nil): Список `{type, arn, id, events, prefix, suffix}`.

```lua
local rules, err, code = s3.getBucketNotification("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  for _, r in ipairs(rules) do print(r.type, r.arn) end
end
```

### setBucketNotification

Заменяет правила уведомлений о событиях.

```lua
ok, err, code = s3.setBucketNotification(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, rules, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `rules` | array | Список правил. `type`: `queue` (по умолчанию), `topic`, `lambda`; `arn` и `events` обязательны. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Получатель должен быть заранее настроен на сервере S3. В MinIO ARN вида `arn:minio:sqs::1:webhook`.

```lua
local ok, err, code = s3.setBucketNotification("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", array({{
  type = "queue",
  arn = "arn:aws:sqs:us-east-1:123456789012:s3-events",
  events = array({"s3:ObjectCreated:*"}),
  prefix = "inbox/",
  suffix = ".pdf"
}}))
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

### removeBucketNotification

Удаляет все правила уведомлений.

```lua
ok, err, code = s3.removeBucketNotification(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.removeBucketNotification("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print("удалено")
end
```

### getBucketReplication

Возвращает настройки репликации.

```lua
config, err, code = s3.getBucketReplication(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `config` (table\|nil): `{Role, Rules}`; пустой список правил, если репликации нет.

```lua
local config, err, code = s3.getBucketReplication("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print(#config.Rules)
end
```

### setBucketReplication

Задаёт репликацию в другой бакет.

```lua
ok, err, code = s3.setBucketReplication(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, config, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `config` | table | `{Role, Rules}`, имена полей как в AWS. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> На обоих бакетах должно быть включено версионирование.

```lua
local ok, err, code = s3.setBucketReplication("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", {
  Role = "arn:aws:iam::123456789012:role/replication",
  Rules = array({{
    ID = "to-archive", Status = "Enabled", Priority = 1,
    DeleteMarkerReplication = {Status = "Disabled"},
    Filter = {Prefix = "2026/"},
    Destination = {Bucket = "arn:aws:s3:::archive"}
  }})
})
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

### removeBucketReplication

Удаляет репликацию.

```lua
ok, err, code = s3.removeBucketReplication(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.removeBucketReplication("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  print("удалено")
end
```

### getBucketObjectLock

Возвращает настройки Object Lock.

```lua
lock, err, code = s3.getBucketObjectLock(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |

**Результат** `lock` (table\|nil): `{enabled, mode, validity, unit}`; срок есть, только если задан.

```lua
local lock, err, code = s3.getBucketObjectLock("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "locked")
if code ~= 0 then
  print(err)
else
  print(lock.enabled, lock.mode, lock.validity, lock.unit)
end
```

### setBucketObjectLock

Задаёт срок хранения для новых объектов. Без `mode` убирает его.

```lua
ok, err, code = s3.setBucketObjectLock(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, mode, validity, unit, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `mode` | string\|nil | `GOVERNANCE` или `COMPLIANCE`. |
| `validity` | integer\|nil | Срок. |
| `unit` | string\|nil | `DAYS` или `YEARS`. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Объект в режиме `COMPLIANCE` нельзя удалить до конца срока никому, включая администратора.

```lua
local ok, err, code = s3.setBucketObjectLock("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "locked", "GOVERNANCE", 30, "DAYS")
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

## Справочник: объекты

### listObjectsPage

Возвращает одну страницу списка: файлы, папки и токен следующей страницы.

```lua
page, err, code = s3.listObjectsPage(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, prefix, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `prefix` | string\|nil | Начало ключа. `""` или `nil` — весь бакет. |
| опция `recursive` | boolean | `true` — все файлы подряд, без разбивки на папки. |
| опция `maxKeys` | integer | Размер страницы, 1–1000. По умолчанию 1000. |
| опция `token` | string | `nextToken` предыдущей страницы. |
| опция `startAfter` | string | Начать после этого ключа. |

**Результат** `page` (table\|nil): `{objects, prefixes, isTruncated, nextToken}`. `objects` — `{name, size, eTag, lastModified, storageClass, owner}`, `prefixes` — папки.

> Для интерфейса используйте эту функцию, а не `listObjects`.

```lua
local page, err, code = s3.listObjectsPage("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/", {maxKeys = 50})
if code ~= 0 then
  print(err)
else
  for _, p in ipairs(page.prefixes) do print("папка", p) end
  for _, o in ipairs(page.objects) do print(o.name, o.size) end
end
```

### listObjects

Возвращает весь список объектов сразу.

```lua
objects, err, code = s3.listObjects(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, prefix, recursive, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `prefix` | string\|nil | Начало ключа. `""` или `nil` — весь бакет. |
| `recursive` | boolean\|nil | `true` — с вложенными папками. Иначе папки приходят как элементы с ключом на `/`. |

**Результат** `objects` (table\|nil): Список `{name, size, eTag, lastModified, storageClass, owner}`.

> На больших бакетах занимает много памяти и времени.

```lua
local objects, err, code = s3.listObjects("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/", true)
if code ~= 0 then
  print(err)
else
  print(#objects)
end
```

### listObjectVersions

Возвращает версии объектов и маркеры удаления, новые первыми.

```lua
list, err, code = s3.listObjectVersions(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, prefix, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `prefix` | string\|nil | Начало ключа. `""` или `nil` — весь бакет. |
| опция `exact` | boolean | Только объект с ключом ровно `prefix`. |
| опция `limit` | integer | Не больше стольких записей. По умолчанию 1000. |

**Результат** `list` (table\|nil): `{versions, isTruncated}`. `versions` — `{name, versionId, isLatest, isDeleteMarker, size, lastModified, …}`.

```lua
local list, err, code = s3.listObjectVersions("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf", {exact = true})
if code ~= 0 then
  print(err)
else
  for _, v in ipairs(list.versions) do print(v.versionId, v.isLatest, v.isDeleteMarker) end
end
```

### statObject

Возвращает свойства объекта без загрузки содержимого.

```lua
stat, err, code = s3.statObject(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |

**Результат** `stat` (table\|nil): `{name, size, eTag, contentType, lastModified, metadata, headers, tagCount, versionId, storageClass, …}`.

> Объекта нет — `code = 3` и `[NoSuchKey]` в тексте ошибки. Ключи `metadata` приходят с заглавной буквы: `author` → `Author`.

```lua
local stat, err, code = s3.statObject("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf")
if code ~= 0 then
  print(err)
else
  print(stat.size, stat.contentType, stat.lastModified)
end
```

### putObject

Загружает содержимое из строки Lua.

```lua
info, err, code = s3.putObject(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, data, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| `data` | string | Содержимое, в том числе двоичное. `""` создаёт пустой объект. |
| опция `contentType` | string | MIME-тип. По умолчанию определяется по расширению ключа. |
| опция `metadata` | table | Свои метаданные `{ключ = "значение"}`. |
| опция `tags` | table | Теги `{ключ = "значение"}`, до 10. |
| опция `cacheControl`, `contentDisposition`, `contentEncoding`, `contentLanguage` | string | Одноимённые HTTP-заголовки объекта. |
| опция `storageClass` | string | Класс хранения: `STANDARD`, `STANDARD_IA`, `GLACIER` … |
| опция `encryption` | string | `AES256` или `aws:kms`. |
| опция `kmsKeyId` | string | Ключ KMS для `aws:kms`. |
| опция `retentionMode`, `retainUntil` | string | Срок хранения: `GOVERNANCE`/`COMPLIANCE` и дата. Только вместе. |
| опция `legalHold` | boolean | Включить юридическую блокировку. |
| опция `partSize` | integer | Размер части при загрузке частями, байт, не меньше 5242880. |

**Результат** `info` (table\|nil): `{bucket, name, size, eTag, versionId, lastModified}`.

> Папка в S3 — это пустой объект с ключом на `/`: `putObject(…, "2026/new/", "")`.

```lua
local info, err, code = s3.putObject("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/note.txt", "текст", {metadata = {author = "aruzhan"}, tags = {type = "note"}})
if code ~= 0 then
  print(err)
else
  print(info.name, info.size)
end
```

### uploadObject

Загружает локальный файл с метаданными, тегами и заголовками. Большие файлы идут частями.

```lua
info, err, code = s3.uploadObject(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, filePath, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| `filePath` | string | Путь к файлу на сервере. |
| опция `contentType` | string | MIME-тип. По умолчанию определяется по расширению ключа. |
| опция `metadata` | table | Свои метаданные `{ключ = "значение"}`. |
| опция `tags` | table | Теги `{ключ = "значение"}`, до 10. |
| опция `cacheControl`, `contentDisposition`, `contentEncoding`, `contentLanguage` | string | Одноимённые HTTP-заголовки объекта. |
| опция `storageClass` | string | Класс хранения: `STANDARD`, `STANDARD_IA`, `GLACIER` … |
| опция `encryption` | string | `AES256` или `aws:kms`. |
| опция `kmsKeyId` | string | Ключ KMS для `aws:kms`. |
| опция `retentionMode`, `retainUntil` | string | Срок хранения: `GOVERNANCE`/`COMPLIANCE` и дата. Только вместе. |
| опция `legalHold` | boolean | Включить юридическую блокировку. |
| опция `partSize` | integer | Размер части при загрузке частями, байт, не меньше 5242880. |

**Результат** `info` (table\|nil): `{bucket, name, size, eTag, versionId, lastModified}`.

```lua
local info, err, code = s3.uploadObject("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf", "/tmp/report.pdf", {contentType = "application/pdf"})
if code ~= 0 then
  print(err)
else
  print(info.name, info.size)
end
```

### downloadObject

Сохраняет объект в файл на сервере, не загружая его в память Lua.

```lua
ok, err, code = s3.downloadObject(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, filePath, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| `filePath` | string | Куда сохранить. Недостающие папки создаются. |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.downloadObject("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf", "/tmp/s3/report.pdf")
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

### getObject

Читает объект целиком в строку Lua.

```lua
data, err, code = s3.getObject(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |

**Результат** `data` (string\|nil): Содержимое объекта.

> Большие файлы сохраняйте через `downloadObject`: здесь содержимое целиком попадает в память.

```lua
local data, err, code = s3.getObject("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf")
if code ~= 0 then
  print(err)
else
  print(#data)
end
```

### getObjectRange

Читает часть объекта.

```lua
data, err, code = s3.getObjectRange(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, offset, length, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| `offset` | integer | Смещение от начала, байт. |
| `length` | integer | Сколько байт прочитать. |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |

**Результат** `data` (string\|nil): Прочитанные байты; короче `length`, если объект закончился.

```lua
local data, err, code = s3.getObjectRange("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/note.txt", 0, 4)
if code ~= 0 then
  print(err)
else
  print(#data)
end
```

### copyObject

Копирует объект на стороне S3, в том числе между бакетами. Объекты больше 5 ГиБ копируются частями.

```lua
info, err, code = s3.copyObject(endpoint, accessKeyId, secretAccessKey, useSSL, srcBucket, srcObject, dstBucket, dstObject, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `srcBucket` | string | Бакет источника. |
| `srcObject` | string | Ключ источника. |
| `dstBucket` | string | Бакет назначения. |
| `dstObject` | string | Ключ назначения. |
| опция `versionId` | string | Версия источника. |
| опция `metadata` | table | Новые метаданные вместо исходных. |
| опция `contentType` | string | Новый MIME-тип. |
| опция `tags` | table | Новые теги вместо исходных. |
| опция `storageClass` | string | Новый класс хранения. |
| опция `encryption`, `kmsKeyId` | string | Шифрование копии. |

**Результат** `info` (table\|nil): `{bucket, name, size, eTag, versionId, lastModified}`.

> Копия поверх себя с `contentType` или `metadata` меняет свойства объекта. Копия с `versionId` поверх себя восстанавливает старую версию.

```lua
local info, err, code = s3.copyObject("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf", "archive", "2026/report.pdf")
if code ~= 0 then
  print(err)
else
  print(info.bucket, info.name)
end
```

### moveObject

Переносит или переименовывает объект: копирует и удаляет источник.

```lua
info, err, code = s3.moveObject(endpoint, accessKeyId, secretAccessKey, useSSL, srcBucket, srcObject, dstBucket, dstObject, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `srcBucket` | string | Бакет источника. |
| `srcObject` | string | Ключ источника. |
| `dstBucket` | string | Бакет назначения. |
| `dstObject` | string | Ключ назначения. |
| опция `metadata` | table | Новые метаданные вместо исходных. |
| опция `contentType` | string | Новый MIME-тип. |
| опция `tags` | table | Новые теги вместо исходных. |
| опция `storageClass` | string | Новый класс хранения. |
| опция `encryption`, `kmsKeyId` | string | Шифрование копии. |

**Результат** `info` (table\|nil): `{bucket, name, size, eTag, versionId, lastModified}`.

> Существующий объект назначения перезаписывается. Если копия создана, а источник удалить не удалось, вернётся ошибка с этим текстом.

```lua
local info, err, code = s3.moveObject("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/note.txt", "documents", "2026/readme.txt")
if code ~= 0 then
  print(err)
else
  print(info.name)
end
```

### removeObject

Удаляет объект или его версию.

```lua
ok, err, code = s3.removeObject(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |
| опция `governanceBypass` | boolean | Обойти срок хранения `GOVERNANCE`. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Удаление несуществующего объекта — успех. В бакете с версиями без `versionId` ставится маркер удаления, данные остаются.

```lua
local ok, err, code = s3.removeObject("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/readme.txt")
if code ~= 0 then
  print(err)
else
  print("удалён")
end
```

### removeObjects

Удаляет список объектов, по 1000 за запрос.

```lua
result, err, code = s3.removeObjects(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, objects, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `objects` | array | Ключи или `{name = "…", versionId = "…"}`. |
| опция `governanceBypass` | boolean | Обойти срок хранения `GOVERNANCE`. |

**Результат** `result` (table\|nil): `{removed, errors}`. `errors` — `{name, versionId, code, error}`.

> `code = 0` не значит, что удалено всё: проверяйте `#result.errors`.

```lua
local result, err, code = s3.removeObjects("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", array({"tmp/1.txt", "tmp/2.txt"}))
if code ~= 0 then
  print(err)
else
  print(result.removed, #result.errors)
end
```

### removePrefix

Удаляет все объекты, ключ которых начинается с `prefix` (удаление папки).

```lua
result, err, code = s3.removePrefix(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, prefix, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `prefix` | string | Начало ключа. Пустая строка запрещена. |
| опция `versions` | boolean | Удалить все версии и маркеры. |
| опция `governanceBypass` | boolean | Обойти срок хранения `GOVERNANCE`. |

**Результат** `result` (table\|nil): `{removed, errors}`.

> Заканчивайте папку на `/`: `"2026"` удалит и `2026/…`, и `2026-old/…`.

```lua
local result, err, code = s3.removePrefix("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "tmp/")
if code ~= 0 then
  print(err)
else
  print(result.removed, #result.errors)
end
```

## Справочник: теги, права и блокировка объекта

### getObjectTagging

Возвращает теги объекта.

```lua
tags, err, code = s3.getObjectTagging(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |

**Результат** `tags` (table\|nil): `{ключ = "значение"}`; пустая таблица, если тегов нет.

```lua
local tags, err, code = s3.getObjectTagging("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf")
if code ~= 0 then
  print(err)
else
  for k, v in pairs(tags) do print(k, v) end
end
```

### setObjectTagging

Заменяет все теги объекта.

```lua
ok, err, code = s3.setObjectTagging(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, tags, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| `tags` | table | `{ключ = "значение"}`, до 10. |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> В тегах допустимы латинские буквы, цифры, пробел и `+ - = . _ : / @`. Кириллица — ошибка с кодом 1.

```lua
local ok, err, code = s3.setObjectTagging("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf", {status = "signed"})
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

### removeObjectTagging

Удаляет теги объекта.

```lua
ok, err, code = s3.removeObjectTagging(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.removeObjectTagging("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf")
if code ~= 0 then
  print(err)
else
  print("удалено")
end
```

### getObjectACL

Возвращает права на объект.

```lua
acl, err, code = s3.getObjectACL(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |

**Результат** `acl` (table\|nil): `{acl, owner, grants}`. `acl` — `private`, `public-read` …; `grants` — `{permission, id, name, uri}`.

> Изменения ACL нет: используйте `setBucketPolicy`.

```lua
local acl, err, code = s3.getObjectACL("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf")
if code ~= 0 then
  print(err)
else
  print(acl.acl, #acl.grants)
end
```

### getObjectRetention

Возвращает срок хранения объекта.

```lua
retention, err, code = s3.getObjectRetention(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |

**Результат** `retention` (table\|nil): `{mode, retainUntil}`; пустая таблица, если срока нет.

```lua
local retention, err, code = s3.getObjectRetention("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "locked", "contract.pdf")
if code ~= 0 then
  print(err)
else
  print(retention.mode, retention.retainUntil)
end
```

### setObjectRetention

Задаёт срок хранения объекта. Без `mode` снимает его.

```lua
ok, err, code = s3.setObjectRetention(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, mode, retainUntil, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| `mode` | string\|nil | `GOVERNANCE` или `COMPLIANCE`. |
| `retainUntil` | string\|number\|nil | Дата в RFC3339, `ГГГГ-ММ-ДД` (UTC) или unix-время. |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |
| опция `governanceBypass` | boolean | Нужен, чтобы сократить или снять срок `GOVERNANCE`. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Бакет должен быть создан с `objectLocking = true`.

```lua
local ok, err, code = s3.setObjectRetention("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "locked", "contract.pdf", "GOVERNANCE", "2031-12-31")
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

### getObjectLegalHold

Проверяет юридическую блокировку объекта.

```lua
enabled, err, code = s3.getObjectLegalHold(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |

**Результат** `enabled` (boolean\|nil): `true`, если блокировка включена.

```lua
local enabled, err, code = s3.getObjectLegalHold("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "locked", "contract.pdf")
if code ~= 0 then
  print(err)
else
  print(enabled)
end
```

### setObjectLegalHold

Включает или снимает юридическую блокировку: объект нельзя удалить, пока она включена.

```lua
ok, err, code = s3.setObjectLegalHold(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, enabled, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| `enabled` | boolean | `true` — включить, `false` — снять. |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.setObjectLegalHold("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "locked", "contract.pdf", true)
if code ~= 0 then
  print(err)
else
  print("сохранено")
end
```

## Справочник: временные ссылки

### presignedGetObject

Создаёт временную ссылку на скачивание. Доступна без ключей S3.

```lua
url, err, code = s3.presignedGetObject(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| опция `expires` | integer | Срок действия, секунд: 1–604800. По умолчанию 3600. |
| опция `versionId` | string | Версия объекта. По умолчанию текущая. |
| опция `fileName` | string | Имя, под которым браузер сохранит файл. |
| опция `inline` | boolean | Открыть в браузере, а не скачивать. |
| опция `contentType` | string | MIME-тип в ответе. |

**Результат** `url` (string\|nil): Ссылка.

```lua
local url, err, code = s3.presignedGetObject("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/report.pdf", {expires = 600, fileName = "Отчёт.pdf"})
if code ~= 0 then
  print(err)
else
  print(url)
end
```

### presignedPutObject

Создаёт временную ссылку на загрузку методом PUT.

```lua
url, err, code = s3.presignedPutObject(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| опция `expires` | integer | Срок действия, секунд: 1–604800. По умолчанию 3600. |

**Результат** `url` (string\|nil): Ссылка.

> Размер и тип файла не ограничиваются. С ограничениями — `presignedPostPolicy`.

```lua
local url, err, code = s3.presignedPutObject("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "inbox/scan.pdf", {expires = 600})
if code ~= 0 then
  print(err)
else
  print(url)
end
```

### presignedPostPolicy

Создаёт данные формы для загрузки из браузера с ограничением размера и типа.

```lua
post, err, code = s3.presignedPostPolicy(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |
| опция `expires` | integer | Срок действия, секунд: 1–604800. По умолчанию 3600. |
| опция `maxSize`, `minSize` | integer | Допустимый размер, байт. |
| опция `contentType` | string | Точный MIME-тип. |
| опция `contentTypePrefix` | string | Начало MIME-типа, например `image/`. |
| опция `keyIsPrefix` | boolean | `object` — начало ключа, полный ключ передаёт браузер. |
| опция `metadata` | table | Метаданные объекта. |

**Результат** `post` (table\|nil): `{url, fields}`: адрес и поля формы.

> Поля `fields` отправляются в multipart-форме до файла, поле `file` — последним. При `keyIsPrefix` браузер сам задаёт `key`, при `contentTypePrefix` — `Content-Type`.

```lua
local post, err, code = s3.presignedPostPolicy("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "inbox/", {keyIsPrefix = true, maxSize = 10485760, contentTypePrefix = "image/"})
if code ~= 0 then
  print(err)
else
  print(post.url, JsonToString(post.fields))
end
```

## Справочник: незавершённые загрузки

### listIncompleteUploads

Возвращает прерванные загрузки частями: они занимают место, но не видны в списке объектов.

```lua
uploads, err, code = s3.listIncompleteUploads(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, prefix, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `prefix` | string\|nil | Начало ключа. `""` или `nil` — весь бакет. |

**Результат** `uploads` (table\|nil): Список `{name, uploadID, size, initiated, storageClass}`.

```lua
local uploads, err, code = s3.listIncompleteUploads("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents")
if code ~= 0 then
  print(err)
else
  for _, u in ipairs(uploads) do print(u.name, u.initiated, u.size) end
end
```

### removeIncompleteUpload

Удаляет все незавершённые загрузки объекта.

```lua
ok, err, code = s3.removeIncompleteUpload(endpoint, accessKeyId, secretAccessKey, useSSL, bucket, object, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `bucket` | string | Имя бакета. |
| `object` | string | Ключ объекта (путь внутри бакета). |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.removeIncompleteUpload("minio.example.com:9000", "ACCESS_KEY", "SECRET_KEY", true, "documents", "2026/video.mp4")
if code ~= 0 then
  print(err)
else
  print("удалено")
end
```

## Справочник: пользователи MinIO

### adminListUsers

Возвращает пользователей сервера MinIO по алфавиту.

```lua
users, err, code = s3.adminListUsers(endpoint, accessKeyId, secretAccessKey, useSSL, options?)
```

**Результат** `users` (table\|nil): Список `{accessKey, status, enabled, policies, memberOf, updatedAt}`. `status` — `enabled` или `disabled`, `policies` — имена политик, `memberOf` — группы. Секретных ключей в нём нет.

> Корневого пользователя (`MINIO_ROOT_USER`) и сервисных ключей в списке нет.

```lua
local users, err, code = s3.adminListUsers("minio.example.com:9000", "ADMIN_KEY", "ADMIN_SECRET", true)
if code ~= 0 then
  print(err)
else
  for _, u in ipairs(users) do print(u.accessKey, u.status, table.concat(u.policies, ", ")) end
end
```

### adminGetUser

Возвращает одного пользователя.

```lua
user, err, code = s3.adminGetUser(endpoint, accessKeyId, secretAccessKey, useSSL, accessKey, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `accessKey` | string | Логин пользователя. |

**Результат** `user` (table\|nil): `{accessKey, status, enabled, policies, memberOf, updatedAt}`. `status` — `enabled` или `disabled`, `policies` — имена политик, `memberOf` — группы.

```lua
local user, err, code = s3.adminGetUser("minio.example.com:9000", "ADMIN_KEY", "ADMIN_SECRET", true, "report-bot")
if code ~= 0 then
  print(err)
else
  print(user.status, table.concat(user.policies, ", "))
end
```

### adminAddUser

Создаёт пользователя. Существующего не меняет.

```lua
ok, err, code = s3.adminAddUser(endpoint, accessKeyId, secretAccessKey, useSSL, accessKey, secretKey, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `accessKey` | string | Логин: от 3 символов, без `=`, `,` и пробелов по краям. |
| `secretKey` | string | Пароль: от 8 символов. |
| опция `policies` | table | Имена политик. Все должны существовать. |
| опция `disabled` | boolean | Создать заблокированным. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Если политики назначить не удалось, созданный пользователь удаляется.

```lua
local ok, err, code = s3.adminAddUser("minio.example.com:9000", "ADMIN_KEY", "ADMIN_SECRET", true, "report-bot", "long-random-secret", {policies = {"readonly"}})
if code ~= 0 then
  print(err)
else
  print("создан")
end
```

### adminSetUserSecret

Меняет секретный ключ. Статус и политики остаются прежними.

```lua
ok, err, code = s3.adminSetUserSecret(endpoint, accessKeyId, secretAccessKey, useSSL, accessKey, secretKey, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `accessKey` | string | Логин пользователя. |
| `secretKey` | string | Новый пароль: от 8 символов. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Старый ключ перестаёт действовать сразу.

```lua
local ok, err, code = s3.adminSetUserSecret("minio.example.com:9000", "ADMIN_KEY", "ADMIN_SECRET", true, "report-bot", "new-long-random-secret")
if code ~= 0 then
  print(err)
else
  print("ключ изменён")
end
```

### adminSetUserStatus

Блокирует или разблокирует пользователя.

```lua
ok, err, code = s3.adminSetUserStatus(endpoint, accessKeyId, secretAccessKey, useSSL, accessKey, status, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `accessKey` | string | Логин пользователя. |
| `status` | boolean\|string | `true` или `"enabled"` — включить, `false` или `"disabled"` — заблокировать. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.adminSetUserStatus("minio.example.com:9000", "ADMIN_KEY", "ADMIN_SECRET", true, "report-bot", false)
if code ~= 0 then
  print(err)
else
  print("заблокирован")
end
```

### adminSetUserPolicies

Заменяет список политик пользователя целиком.

```lua
ok, err, code = s3.adminSetUserPolicies(endpoint, accessKeyId, secretAccessKey, useSSL, accessKey, policies, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `accessKey` | string | Логин пользователя. |
| `policies` | table\|string | Имена политик. `{}` снимает все. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Права, полученные через группы, не меняются.

```lua
local ok, err, code = s3.adminSetUserPolicies("minio.example.com:9000", "ADMIN_KEY", "ADMIN_SECRET", true, "report-bot", {"readonly", "app-documents-read"})
if code ~= 0 then
  print(err)
else
  print("права изменены")
end
```

### adminRemoveUser

Удаляет пользователя вместе с его сервисными ключами.

```lua
ok, err, code = s3.adminRemoveUser(endpoint, accessKeyId, secretAccessKey, useSSL, accessKey, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `accessKey` | string | Логин пользователя. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

```lua
local ok, err, code = s3.adminRemoveUser("minio.example.com:9000", "ADMIN_KEY", "ADMIN_SECRET", true, "report-bot")
if code ~= 0 then
  print(err)
else
  print("удалён")
end
```

## Справочник: политики MinIO

### adminListPolicies

Возвращает политики сервера по алфавиту.

```lua
policies, err, code = s3.adminListPolicies(endpoint, accessKeyId, secretAccessKey, useSSL, options?)
```

**Результат** `policies` (table\|nil): Список `{name, policy}`, `policy` — таблица с документом политики.

```lua
local policies, err, code = s3.adminListPolicies("minio.example.com:9000", "ADMIN_KEY", "ADMIN_SECRET", true)
if code ~= 0 then
  print(err)
else
  for _, p in ipairs(policies) do print(p.name, JsonToString(p.policy)) end
end
```

### adminSetPolicy

Создаёт политику или заменяет её целиком.

```lua
ok, err, code = s3.adminSetPolicy(endpoint, accessKeyId, secretAccessKey, useSSL, name, policy, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `name` | string | Имя политики, без запятых и пробелов по краям. |
| `policy` | table\|string | Документ политики: таблица или строка JSON. Массивы в таблице — через `array()`. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Политику с тем же именем функция перезапишет без предупреждения. Права всех её пользователей изменятся сразу.

```lua
local ok, err, code = s3.adminSetPolicy("minio.example.com:9000", "ADMIN_KEY", "ADMIN_SECRET", true, "app-documents-read", '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":["s3:GetObject"],"Resource":["arn:aws:s3:::documents/*"]}]}')
if code ~= 0 then
  print(err)
else
  print("сохранена")
end
```

### adminRemovePolicy

Удаляет политику.

```lua
ok, err, code = s3.adminRemovePolicy(endpoint, accessKeyId, secretAccessKey, useSSL, name, options?)
```

| Параметр | Тип | Описание |
|---|---|---|
| `name` | string | Имя политики. |

**Результат** `ok` (boolean\|nil): `true` при успехе.

> Сначала снимите политику с пользователей через `s3.adminSetUserPolicies`.

```lua
local ok, err, code = s3.adminRemovePolicy("minio.example.com:9000", "ADMIN_KEY", "ADMIN_SECRET", true, "app-documents-read")
if code ~= 0 then
  print(err)
else
  print("удалена")
end
```
