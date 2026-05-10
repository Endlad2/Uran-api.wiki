# Uran Telegram API

## Базовый URL
```
http://localhost:9870
```

---

## Методы конфигурации и проверки

### `POST /configure`
**Описание:** Сохраняет API ID и API Hash в конфигурационный файл. Обязателен для вызова перед любыми другими методами.

**Параметры (query params):**
- `app_id` (обязательный) - API ID из https://my.telegram.org/apps
- `app_hash` (обязательный) - API Hash из https://my.telegram.org/apps

**Пример запроса:**
```
POST /configure?app_id=12345678&app_hash=abcdef1234567890
```

**Ответ:**
```json
{"status": "success", "message": "Configuration saved"}
```

---

### `GET /test/configure`
**Описание:** Проверяет наличие и корректность конфигурационного файла tg_config.ini.

**Параметры:** нет

**Пример запроса:**
```
GET /test/configure
```

**Ответ (не настроен):**
```json
{"status": false, "message": "Configuration not filled or contains placeholder values"}
```

**Ответ (настроен):**
```json
{"status": true, "message": "Configuration is valid"}
```

---

### `GET /test/auth`
**Описание:** Проверяет наличие активной авторизованной сессии.

**Параметры:** нет

**Пример запроса:**
```
GET /test/auth
```

**Ответ (сессия есть):**
```json
{"status": true, "message": "Active session found"}
```

**Ответ (сессии нет):**
```json
{"status": false, "message": "No active session. Please login first"}
```

---

### `GET /get_me`
**Описание:** Возвращает информацию о текущем авторизованном пользователе.

**Параметры:** нет

**Пример запроса:**
```
GET /get_me
```

**Ответ:**
```json
{
  "status": "success",
  "user": {
    "id": 123456789,
    "first_name": "Иван",
    "last_name": "Петров",
    "username": "ivanpetrov",
    "phone": "+79991234567",
    "is_bot": false,
    "is_premium": true,
    "photo": {
      "id": "1234567890123456789",
      "has_photo": true
    }
  }
}
```

**Ошибка (не авторизован):**
```json
{"error": "Not authorized. Please login first"}
```

---

## Методы аутентификации

### `GET /login/tel`
**Описание:** Отправляет код подтверждения на указанный номер телефона.

**Параметры (query params):**
- `number` (обязательный) - номер телефона в международном формате (например, +79991234567)

**Пример запроса:**
```
GET /login/tel?number=+79991234567
```

**Ответ:**
```json
{"status": "code_sent", "phone": "+79991234567"}
```

**Ошибка:**
```json
{"error": "Phone number required"}
```

---

### `GET /login/tel/code`
**Описание:** Подтверждает код и завершает авторизацию.

**Параметры (query params):**
- `code` (обязательный) - код подтверждения из Telegram
- `phone` (опциональный) - номер телефона

**Пример запроса:**
```
GET /login/tel/code?code=12345&phone=+79991234567
```

**Ответ:**
```json
{
  "status": "success",
  "user": {
    "id": 123456789,
    "first_name": "Иван",
    "username": "ivan",
    "phone": "+79991234567"
  }
}
```

**Ответ (нужен пароль 2FA):**
```json
{"status": "password_needed"}
```

---

## Методы работы с чатами

### `GET /chat_list`
**Описание:** Возвращает список последних 100 диалогов (чатов) пользователя.

**Параметры:** нет

**Пример запроса:**
```
GET /chat_list
```

**Ответ:**
```json
{
  "chats": [
    {
      "id": 123456789,
      "name": "Иван Петров",
      "type": "user",
      "unread": 2
    },
    {
      "id": -1001234567890,
      "name": "Telegram News",
      "type": "channel",
      "unread": 0
    }
  ]
}
```

**Ответ (из кэша):**
```json
{
  "chats": [...],
  "cached": true
}
```

---

### `GET /get_messages/username`
**Описание:** Получает сообщения из чата по username.

**Параметры (query params):**
- `username` (обязательный) - username (с @ или без)
- `limit` (опциональный) - количество сообщений (по умолчанию 50)

**Пример запроса:**
```
GET /get_messages/username?username=@durov&limit=20
```

**Ответ:**
```json
{
  "chat_id": 123456789,
  "chat_name": "Pavel Durov",
  "messages": [
    {
      "id": 123,
      "sender": "Pavel Durov",
      "sender_id": 123456789,
      "text": "Привет мир!",
      "date": "2024-01-15T10:30:00",
      "media": "http://localhost:9870/get_asset/photo?asset_id=abc123"
    }
  ]
}
```

---

### `GET /get_messages/id`
**Описание:** Получает сообщения из чата по числовому ID.

**Параметры (query params):**
- `id` (обязательный) - числовой ID чата
- `limit` (опциональный) - количество сообщений (по умолчанию 50)

**Пример запроса:**
```
GET /get_messages/id?id=123456789&limit=30
```

**Ответ:**
```json
{
  "chat_id": 123456789,
  "chat_name": "Иван Петров",
  "messages": [
    {
      "id": 456,
      "sender": "Иван Петров",
      "sender_id": 123456789,
      "text": "Привет!",
      "date": "2024-01-15T10:35:00"
    }
  ]
}
```

**Ответ (из кэша):**
```json
{
  "chat_id": 123456789,
  "chat_name": "Иван Петров",
  "messages": [...],
  "cached": true
}
```

---

### `GET /get_messages/id?with_media=true`
**Описание:** При использовании медиафайлов в ответе добавляется поле `media`:

```json
{
  "id": 789,
  "sender": "Иван",
  "sender_id": 123456789,
  "text": "Смотри фото",
  "date": "2024-01-15T10:40:00",
  "media": "http://localhost:9870/get_asset/photo?asset_id=def456"
}
```

**Типы медиа:**
- `photo` - фотография
- `video` - видео
- `video_note` - кружок
- `sticker` - стикер (добавляется поле `sticker_emoji`)
- `document` - документ

---

## Методы отправки сообщений

### `POST /send_message/username`
**Описание:** Отправляет текстовое сообщение по username.

**Параметры (query params):**
- `username` (обязательный) - username получателя

**Тело запроса (JSON):**
- `message` (обязательный) - текст сообщения

**Пример запроса:**
```
POST /send_message/username?username=@durov
Content-Type: application/json

{"message": "Привет!"}
```

**Ответ:**
```json
{
  "status": "sent",
  "message_id": 456,
  "date": "2024-01-15T10:35:00"
}
```

---

### `POST /send_message/id`
**Описание:** Отправляет текстовое сообщение по ID чата.

**Параметры (query params):**
- `id` (обязательный) - ID чата

**Тело запроса (JSON):**
- `message` (обязательный) - текст сообщения

**Пример запроса:**
```
POST /send_message/id?id=123456789
Content-Type: application/json

{"message": "Привет!"}
```

**Ответ:** аналогичен `/send_message/username`

---

## Методы получения медиафайлов

### `GET /get_asset/avatar`
**Описание:** Возвращает аватар пользователя или канала.

**Параметры (query params):**
- `id` (опциональный) - ID пользователя
- `username` (опциональный) - username

**Пример запроса:**
```
GET /get_asset/avatar?id=123456789
GET /get_asset/avatar?username=@durov
```

**Ответ:** файл JPEG или ошибка 404

---

### `GET /get_asset/photo`
**Описание:** Возвращает кэшированное фото по asset_id.

**Параметры (query params):**
- `asset_id` (обязательный) - ID ассета

**Пример запроса:**
```
GET /get_asset/photo?asset_id=abc123def456
```

**Ответ:** файл JPEG

---

### `GET /get_asset/video`
**Описание:** Возвращает кэшированное видео (для видео >20MB - стриминг).

**Параметры (query params):**
- `asset_id` (обязательный) - ID ассета

**Пример запроса:**
```
GET /get_asset/video?asset_id=abc123def456
```

**Ответ:** файл MP4

---

### `GET /get_asset/sticker`
**Описание:** Возвращает кэшированный стикер.

**Параметры (query params):**
- `asset_id` (обязательный) - ID ассета

**Пример запроса:**
```
GET /get_asset/sticker?asset_id=abc123def456
```

**Ответ:** файл WebP

---

### `GET /get_asset/document`
**Описание:** Возвращает кэшированный документ.

**Параметры (query params):**
- `asset_id` (обязательный) - ID ассета

**Пример запроса:**
```
GET /get_asset/document?asset_id=abc123def456
```

**Ответ:** файл (вложение)

---

## Методы управления кэшем

### `POST /clean_cache`
**Описание:** Принудительно очищает весь кэш.

**Параметры:** нет

**Пример запроса:**
```
POST /clean_cache
```

**Ответ:**
```json
{"status": "cache_cleaned"}
```

---

## Поля сообщений

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | integer | ID сообщения |
| `sender` | string | Имя отправителя |
| `sender_id` | integer/null | ID отправителя |
| `text` | string/null | Текст сообщения |
| `date` | string | Дата в ISO формате |
| `media` | string/null | URL медиафайла |
| `sticker_emoji` | string/null | Эмодзи стикера |

## Коды ошибок

| Код | Описание |
|-----|----------|
| 400 | Неверные параметры |
| 401 | Не авторизован |
| 403 | Требуется пароль 2FA |
| 404 | Ресурс не найден |
| 500 | Внутренняя ошибка |

## Особенности

1. **Кэширование:** Сообщения и чаты кэшируются в SQLite
2. **Медиафайлы:** Автоматически скачиваются и сохраняются в ZIP-архив
3. **Сессии:** Автоматически сохраняются и восстанавливаются
4. **Большие видео:** Видео >20MB не кэшируются, а стримятся напрямую
5. **Автоочистка:** Кэш очищается каждый час