Путь `\user\[username]\password` позволяет изменить пароль пользователя

## POST

Принимает body-параметр newPassword со значением нового пароля.
Требует авторизацию[документация не написала].

### Пример запроса:
```javascript
fetch('https://link.fb24m.ru/api/user/fb24m/password', {
    body: JSON.stringify({
        newPassword: "new-password"
    }),
    headers: {
        'Authorization': `Bearer ${TOKEN}`
    }
})
```

### Ответы:

Если токен неверный / отсутствует:

```json
{
    "ok": false,
    "code": 401,
    "message": "Not authorized"
}
```

Если пароль успешно изменен

```json
{
    "ok": false,
    "code": 200,
    "message": "Пароль успешно изменен"
}
```

Обратите внимание, что при смене пароля токен моментально перестеат работать, поэтому сделать новые POST-запросы и некоторые другие с этим токеном будет уже нельзя. Однако, большинство GET-запросов продолжат работать, так как они не содержат конфиденциальной информации о пользователе.

Исходный код роута: [https://github.com/fb24m/link/blob/main/src/app/api/user/%5Busername%5D/password/route.ts](https://github.com/fb24m/link/blob/main/src/app/api/user/%5Busername%5D/password/route.ts)