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
[Authorization](https://github.com/tamagochy/tamagotchi-authorization/blob/master/swagger.yaml)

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

4. Выполняется проверка, что пользователь с указанными логином есть в базе данных (таблица `USER`)  (Проверка не выполняется: [EC-BadCredentials](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badcredentials))

5. Выполняется проверка, что введённый пароль совпадает с паролем для введённого логина (Проверка не выполняется: [EC-BadCredentials](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badcredentials))

6. Генерируется JWT-токен доступа для пользователя. Формируется ответ вызывающей стороне c HTTP status 200:
```
{
   "data": <token>
}
```

## registration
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
<tr><td>password и passwordConfirm</td><td>Поля password и passwordConfirm совпадают</td><td>validation.Incorrect</td></tr>
<tr><td>email</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>email</td><td>Поле соответствует маске, описанной регулярным выражением</td><td>validation.Incorrect</td></tr>
</table>

[Регулярное выражение для проверки адреса электронной почты](https://github.com/tamagochy/tamagotchi/wiki/%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC%D1%8B-%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B8-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)

4. Выполняется проверка, что пользователь с указанными логином `request.body.login` и адресом электронной почты `request.body.email` отсутствует в базе данных (таблица `USER`) (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.UserAlreadyExists)

5. Создается новая сущность user (EC-Exception):

<table>
<tr><th>Атрибут</th><th>Значение</th></tr>
<tr><td>LOGIN</td><td>Значение request.body/login</td></tr>
<tr><td>PASSWORD</td><td>Шифрованное алгоритмом bcrypt значение request.body/password</td></tr>
<tr><td>EMAIL</td><td>Значение request.body/email</td></tr>
</table>

6. Формируется ответ вызывающей стороне c HTTP status 201

```
{
    data: {
            "success": true
    }
}
```

## restoreAccess
Назначение: восстановление доступа пользователя к системе

Пользователь может восстановить доступ к учётной записи используя логин `USER.LOGIN` или адрес электронной почты `USER.EMAIL`, которые были указаны при регистрации.

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметра запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется валидация переданного значения в соответствии со следующими правилами ([EC-Validation](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-validation)):
<table>
<tr><th>Параметр</th><th>Описание проверки</th><th>Код ошибки</th></tr>
<tr><td>userIdentityData</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
</table>

4. Переданное значение `userIdentityData` может быть как и логином `USER.LOGIN`, так и адресом электронной почты `USER.EMAIL`. Выполняется поиск пользователя в базе данных (таблица `USER`), используя `userIdentityData` в качестве логина `USER.LOGIN` или адреса электронной почты `USER.EMAIL`. Если пользователь не найден ([EC-NotFound](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-notfound)).

5. Генерируется код подтверждения. 

Код подтверждения представляет строку зашифрованную алгоритмом bcrypt состоящую из User.ID + текущее системное время в миллисекундах. Количество итераций (rounds), используемых при шифровании 4. Пример:
```
Пароль: test 
Количество итераций (rounds): 4 
Сгенерированный код подтверждения: a4$sOuXaW8qH1F1aGlZXXtH7ukoaT3tJZrvnAIbZIFgp4VwRdo26OBG6
```

6. Создаётся сущность в таблице CONFIRMATION_CODE. 
<table>
<tr><th>Атрибут</th><th>Значение</th></tr>
<tr><td>USER_ID</td><td>Значение ID найденного пользователя</td></tr>
<tr><td>VALUE</td><td>Значение сгенерированного кода подтверждения</td></tr>
<tr><td>CREATION_TIME</td><td>Текущее системное время</td></tr>
<tr><td>ACTIVE</td><td>TRUE</td></tr>
</table>

7. Генерируется письмо следующего содержания:

> <USER.LOGIN>, Вы запросили процедуру восстановления пароля в приложении "Уход за питомцем". Для продолжения восстановления пароля перейдите по ссылке: <APPLICATION_URL>/restoreAccessConfirm/?confirmationCodeValue=<код подтверждения>. Если Вы не запрашивали процедуру восстановления пароля, пожалуйста, игнорируйте это письмо.

После генерации письмо отправляется по адресу электронной почты `USER.EMAIL`, указанному пользователем при регистрации.
При переходе на страницу подтверждения восстановления пароля значение из параметра запроса `confirmationCode` подставляется в соответствующее поле формы подтверждения пароля. 

8. Формируется ответ вызывающей стороне c HTTP status 200.

```
{
    data: {
            "success": true
    }
}
```

## restoreAccessConfirm
Назначение: подтверждение восстановления доступа пользователя к системе

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметра запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется валидация переданного значения в соответствии со следующими правилами ([EC-Validation](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-validation)):
<table>
<tr><th>Параметр</th><th>Описание проверки</th><th>Код ошибки</th></tr>
<tr><td>confirmationCodeValue</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>confirmationCodeValue</td><td>Длина кода подтверждения == 64 символа</td><td>validation.Incorrect</td></tr>
<tr><td>newPassword</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>newPassword</td><td>Длина пароля >= 8 и <= 24 символов</td><td>validation.Incorrect</td></tr>
<tr><td>repeatedNewPassword</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>repeatedNewPassword</td><td>Длина повторённого пароля >= 8 и <= 24 символов</td><td>validation.Incorrect</td></tr>
<tr><td>newPassword и repeatedNewPassword</td><td>Поля newPassword и repeatedNewPassword совпадают</td><td>validation.Incorrect</td></tr>
</table>

4. Выполняется поиск кода подтверждения в таблице `CONFIRMATION_CODE` по полю `VALUE`, используя значение ```request.body.confirmationCodeValue```. Код подтверждения не найден ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest))

```
{
    errors: [
        {
            "code":"confirmationCode.Incorrect"
        }
    ]
}
```

5. Выполняется проверка, что код подтверждения не использован для восстановления `CONFIRMATION_CODE.ACTIVE != FALSE`. Проверка не пройдена ([EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business)) 

```
{
    errors: [
        {
            "code":"confirmationCode.Inactive"
        }
    ]
}
```

6. Выполняется проверка, что для найденного кода подтверждения текущее системное время попадает в диапазон между `CONFIRMATION_CODE.CREATION_TIME` и `CONFIRMATION_CODE.CREATION_TIME` + значение системного параметра `CONFIRMATION_CODE_LIFE_TIME`. `CONFIRMATION_CODE_LIFE_TIME` измеряется в секундах. Значение по умолчанию 300. Неуспешная проверка ([EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business)) 

```
{
    errors: [
        {
            "code":"confirmationCode.Expired"
        }
    ]
}
```

7. Текущий пользовательский пароль заменяется на переданное в запросе шифрованное алгоритмом bcrypt значение ```request.body.newPassword```

8. Полю `CONFIRMATION_CODE.ACTIVE` текущего кода подтверждения присваивается значение `FALSE`.

9. Формируется ответ вызывающей стороне c HTTP status 200.
```
{
    data: {
            "success": true
    }
}
```
# Структура и содержание таблиц
## Структура таблицы USER 
<table>
<tr><th>Название атрибута</th><th>Тип</th><th>Опции</th></tr>
<tr><td>ID</td><td>BIGSERIAL</td><td>PRIMARY KEY</td></tr>
<tr><td>LOGIN</td><td>varchar(24)</td><td>NOT NULL</td></tr>
<tr><td>PASSWORD</td><td>varchar(24)</td><td>NOT NULL</td></tr>
<tr><td>EMAIL</td><td>varchar(100)</td><td>NOT NULL</td></tr>
</table>

## Структура таблицы CONFIRMATION_CODE
<table>
<tr><th>Название атрибута</th><th>Тип</th><th>Опции</th></tr>
<tr><td>ID</td><td>BIGSERIAL</td><td>PRIMARY KEY</td></tr>
<tr><td>USER_ID</td><td>BIGINT</td><td>FOREIGN KEY (USER_ID) REFERENCES USER(ID)</td></tr>
<tr><td>VALUE</td><td>varchar(64)</td><td>NOT NULL</td></tr>
<tr><td>CREATION_TIME</td><td>Date</td><td>NOT NULL</td></tr>
<tr><td>ACTIVE</td><td>Boolean</td><td>NOT NULL</td></tr>
</table>

## Конфигурационные параметры
<table>
<tr><th>Название атрибута</th><th>Описание</th><th>Значение</th></tr>
<tr><td>CONFIRMATION_CODE_LIFE_TIME</td><td>Время жизни кода подтверждения. Хранится в файле конфигурации для микросервиса. Измеряется в секундах</td><td>300</td></tr>
<tr><td>APPLICATION_URL</td><td>Адрес фронтенд приложения. Хранится в файле конфигурации для микросервиса.</td><td>Требует уточнения</td></tr>
</table>

# Регулярное выражение для проверки, является ли строка адресом электронной почты

(?:[a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*|"(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])*")@(?:(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?|\[(?:(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9]))\.){3}(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9])|[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])+)\])
