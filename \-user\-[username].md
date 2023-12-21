Путь `/user/[username]` разрешает получить все данные профиля пользователя по нику (кроме конфиденциальных)

### GET

Запрос: `https://link.fb24m.ru/api/user/fb24m`

Ответ:
```json
{
  "ok": true,
  "code": 200,
  "message": "success",
  "user": { 
    "id": 3,
    "avatar": "blob:nodedata:343e9ac2-432f-45b0-8205-4eb1ce93ff3e",
    "email": "fakem1ner@yandex.ru", 
    "username": "fb24m",
    "bio": "профессионально нажимаю кнопки",
    "subscribedTo":"null1010,,10,,3,,9,",
    "subscribers":3,
    "badge":"NextLink"
  }
}
```

Неудачный запрос: `https://link.fb24m.ru/api/user/thisuserdoesnotexists`

Ответ:
```json
{
  "ok": false,
  "code": 404,
  "message": "not found",
  "user": {}
}
```