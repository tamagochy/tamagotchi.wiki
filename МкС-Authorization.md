## Общие сведения

<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>Техническое название сервиса</td><td>Authorization</td></tr>
<tr><td>Назначение сервиса</td><td>Микросервис, осуществляющий работу с данными пользователя</td></tr>
<tr><td>Транспортный протокол</td><td>HTTP</td></tr>
<tr><td>Тип сервиса</td><td>REST</td></tr>
<tr><td>Кодировка</td><td>UTF-8</td></tr>
<tr><td>Статус</td><td>Не согласован</td></tr>
<tr><td>Версия</td><td>1.0.0</td></tr>
</table>

## Протокол
ссылка на yaml


## login
Назначение: авторизация пользователя в системе

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется валидация переданных значений в соответствии со следующими правилами ([EC-Validation](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-validation)):
<table>
<tr><th>Параметр</th><th>Описание проверки</th><th>Код ошибки</th></tr>
<tr><td>login</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>login</td><td>Длина логина >= 3 и <= 24 символов</td><td>validation.Incorrect</td></tr>
<tr><td>password</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>password</td><td>Длина пароля >= 8 и <= 24 символов</td><td>validation.Incorrect</td></tr>
</table>

4. Выполняется проверка, что пользователь зарегистрирован, т.е. введённый логин есть в базе данных (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.UserNotRegistred)

5. Выполняется проверка, что введённый пароль совпадает с паролем для введённого логина (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.WrongPassword)

6. Генерируется токен доступа для пользователя. Формируется ответ вызывающей стороне c HTTP status 200:
```
{
    "data": [
        {
            "token": <token.value>
        }
    ]
}
```

# registration
Метод, регистрирующий пользователя в системе.

Входные параметры (передаются в теле запроса в формате json)
* login
* password
* passwordConfirm
* email

Выходные параметры:
* "Ok"

***

## login
Назначение: регистрация пользователя в системе

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется валидация переданных значений в соответствии со следующими правилами ([EC-Validation](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-validation)):
<table>
<tr><th>Параметр</th><th>Описание проверки</th><th>Код ошибки</th></tr>
<tr><td>login</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>login</td><td>Длина логина >= 3 и <= 24 символов</td><td>validation.Incorrect</td></tr>
<tr><td>password</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>password</td><td>Длина пароля >= 8 и <= 24 символов</td><td>validation.Incorrect</td></tr>
<tr><td>passwordConfirm</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>passwordConfirm</td><td>Длина пароля >= 8 и <= 24 символов</td><td>validation.Incorrect</td></tr>
<tr><td>email</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>email</td><td>Поле соответствует маске, описанной [Ссылка](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-Authorization#%D0%A0%D0%B5%D0%B3%D1%83%D0%BB%D1%8F%D1%80%D0%BD%D0%BE%D0%B5-%D0%B2%D1%8B%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B4%D0%BB%D1%8F-%D0%B2%D0%B0%D0%BB%D0%B8%D0%B4%D0%B0%D1%86%D0%B8%D0%B8-%D0%B0%D0%B4%D1%80%D0%B5%D1%81%D0%B0-%D1%8D%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D0%BD%D0%BD%D0%BE%D0%B9-%D0%BF%D0%BE%D1%87%D1%82%D1%8B)</td><td>validation.Incorrect</td></tr>

</table>

4. Выполняется проверка, что пользователь зарегистрирован, т.е. введённый логин есть в базе данных (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.UserNotRegistred)

5. Выполняется проверка, что введённый пароль совпадает с паролем для введённого логина (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.WrongPassword)

6. Генерируется токен доступа для пользователя. Формируется ответ вызывающей стороне c HTTP status 200:
```
{
    "data": [
        {
            "token": <token.value>
        }
    ]
}
```

# sendpageaccess
Метод, отправляющий пользователю на почту страницу восстановления доступа

Входные параметры (передаются в теле запроса в формате json)
* login
* pageAccess

Выходные параметры:
* "Ok"


***

# passwordrecovery
Метод для обновления пароля

Входные параметры (передаются в теле запроса в формате json)
* login
* newPassword

Выходные параметры:
* "Ok"

***

## Регулярное выражение для валидации адреса электронной почты
```
(?:[a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*|"(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])*")@(?:(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?|\[(?:(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9]))\.){3}(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9])|[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])+)\])
```
