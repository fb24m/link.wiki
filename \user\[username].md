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
    "avatar": "https://0.gravatar.com/avatar/d558e89e93013c385f8dde37f3cf4dd787fabe99e95b58157ab405359d2b3392", // ссылка на аватар
    "email": "fakem1ner@yandex.ru", 
    "username": "fb24m",
    "bio": "профессионально нажимаю кнопки",
    "subscribedTo":"null1010,,10,,3,,9,",
    "subscribers":3,
    "badge":"NextLink",
    "pronouns": "" // местоимения (если есть)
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