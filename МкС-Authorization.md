## Общие сведения

<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>Техническое название сервиса</td><td>Authorization</td></tr>
<tr><td>Назначение сервиса</td><td>Микросервис, реализующий работу с данными пользователя</td></tr>
<tr><td>Транспортный протокол</td><td>HTTP</td></tr>
<tr><td>Тип сервиса</td><td>REST</td></tr>
<tr><td>Кодировка</td><td>UTF-8</td></tr>
<tr><td>Статус</td><td>Согласован</td></tr>
<tr><td>Версия</td><td>1.0.1</td></tr>
</table>

## Протокол
[Authorization](https://github.com/tamagochy/tamagotchi/blob/master/swagger/v1/authorization.yaml)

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

4. Выполняется поиск пользователя request.body/login = USERS.LOGIN (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.UserNotFound))

5. Выполняется проверка на совпадение логина и пароля (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.BadCredentials)):
* bcrypt(request.body/password, COUNT_ROUND) = значение USERS.PASSWORD, где request.body/login = USERS.LOGIN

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
<tr><td>email</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>email</td><td>Максимальная длина соответствует 100 символам</td><td>validation.Incorrect</td></tr>
<tr><td>email</td><td>Поле соответствует регулярному выражению ^[A-Za-z]\S+@[A-Za-z]+\.[A-Za-z]{2,5}$</td><td>validation.Incorrect</td></tr>
</table>

4. Выполняется [проверка эквивалентности паролей](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-Authorization#%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D1%8D%D0%BA%D0%B2%D0%B8%D0%B2%D0%B0%D0%BB%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D1%81%D1%82%D0%B8-%D0%BF%D0%B0%D1%80%D0%BE%D0%BB%D0%B5%D0%B9)

5. Выполняется проверка, что данные о пользователе (request.body/login или request.body/email) отсутствуют в базе (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.UserAlreadyExists):
* request.body/login != USERS.LOGIN
* request.body/email != USERS.EMAIL

6. Создается сущность USERS ([EC-Exception](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-exception))

<table>
<tr><th>Атрибут</th><th>Значение</th></tr>
<tr><td>LOGIN</td><td>Значение request.body/login</td></tr>
<tr><td>PASSWORD</td><td>Шифрованное алгоритмом bcrypt значение request.body/password</td></tr>
<tr><td>EMAIL</td><td>Значение request.body/email</td></tr>
</table>

7. После чего сущность добавляется в таблицу USERS
8. Формируется ответ вызывающей стороне c HTTP status 201

```
{
    data: {
            "succeed": true
    }
}
```

## restoreAccess
Назначение: восстановление доступа пользователя к системе

Пользователь может восстановить доступ к учётной записи используя логин USERS.LOGIN или адрес электронной почты USERS.EMAIL, которые были указаны при регистрации.

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметра запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется валидация переданного значения в соответствии со следующими правилами ([EC-Validation](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-validation)):
<table>
<tr><th>Параметр</th><th>Описание проверки</th><th>Код ошибки</th></tr>
<tr><td>userIdentityData</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
</table>

4. Переданное значение  request.body/userIdentityData может быть как и логином USERS.LOGIN, так и адресом электронной почты USERS.EMAIL. Выполняется поиск пользователя в базе данных:
*  request.body/userIdentityData = USERS.LOGIN или USERS.EMAIL (Если пользователь не найден ([EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.UserNotFound).

5. Генерируется код подтверждения. 

Код подтверждения представляет строку зашифрованную алгоритмом bcrypt(USERS.ID + текущее системное время в миллисекундах, COUNT_ROUND) 

```
Пример:
	Пароль: test 
	Сгенерированный код подтверждения: a4$sOuXaW8qH1F1aGlZXXtH7ukoaT3tJZrvnAIbZIFgp4VwRdo26OBG6
```

6. Создаётся сущность CONFIRMATION_CODES ([EC-Exception](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-exception)) 
<table>
<tr><th>Атрибут</th><th>Значение</th></tr>
<tr><td>USERS_ID</td><td>Значение ID найденного пользователя</td></tr>
<tr><td>VALUE</td><td>Значение сгенерированного кода подтверждения</td></tr>
<tr><td>CREATION_TIME</td><td>Текущее системное время</td></tr>
<tr><td>ACTIVE</td><td>TRUE</td></tr>
</table>

7. После чего сущность добавляется в таблицу CONFIRMATION_CODES 
8. Генерируется письмо следующего содержания:

> <USERS.LOGIN>, Вы запросили процедуру восстановления пароля в приложении "Тамагочи". Для продолжения восстановления пароля перейдите по ссылке: <APPLICATION_URL>/restoreAccessConfirm/?confirmationCode=<CONFIRMATION_CODES.VALUE>. Если Вы не запрашивали процедуру восстановления пароля, пожалуйста, игнорируйте это письмо.

Где 
- <USERS.LOGIN> - значение USERS.LOGIN
- <APPLICATION_URL> - значение ([Конфигурационного параметра](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-Authorization#%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B))  
- <CONFIRMATION_CODES.VALUE> - значение CONFIRMATION_CODES.VALUE

```
Замечание: 
	Перейдя по сгенерированной ссылке, выполняются следующие действия:
		1. Откроется форма восстановления пароля
		2. Значение <CONFIRMATION_CODE.VALUE> будет использоваться на фронте для отправки запроса restoreAccessConfirm
``` 

9. Формируется ответ вызывающей стороне c HTTP status 200.

```
{
    data: {
            "succeed": true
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
<tr><td>confirmationCode</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>confirmationCode</td><td>Длина кода подтверждения == 64 символа</td><td>validation.Incorrect</td></tr>
<tr><td>newPassword</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>newPassword</td><td>Длина пароля >= 8 и <= 24 символов</td><td>validation.Incorrect</td></tr>
<tr><td>repeatedNewPassword</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>repeatedNewPassword</td><td>Длина повторённого пароля >= 8 и <= 24 символов</td><td>validation.Incorrect</td></tr>
</table>

4. Выполняется [проверка эквивалентности паролей](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-Authorization#%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D1%8D%D0%BA%D0%B2%D0%B8%D0%B2%D0%B0%D0%BB%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D1%81%D1%82%D0%B8-%D0%BF%D0%B0%D1%80%D0%BE%D0%BB%D0%B5%D0%B9)

5. Выполняется поиск кода подтверждения в таблице CONFIRMATION_CODES по полю CONFIRMATION_CODES.VALUE, используя значение request.body/confirmationCode. (Проверка не выполняется ([EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business)))

6. Выполняется проверка, что код подтверждения не использован для восстановления CONFIRMATION_CODES.ACTIVE = TRUE. (Проверка не выполняется ([EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.Inactive))

7. Выполняется проверка для найденного кода подтверждения (Проверка не выполняется ([EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.Expired)):
* текущее время >= CONFIRMATION_CODES.CREATION_TIME и текущее время <= CONFIRMATION_CODES.CREATION_TIME + значение системного параметра CONFIRMATION_CODE_LIFE_TIME. 

8. Текущий пользовательский пароль заменяется на переданное в запросе шифрованное алгоритмом bcrypt значение request.body/newPassword

9. Полю CONFIRMATION_CODES.ACTIVE текущего кода подтверждения присваивается значение FALSE ([EC-Exception](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-exception)).

10. Формируется ответ вызывающей стороне c HTTP status 200.
```
{
    data: {
            "succeed": true
    }
}
```
## getUserLogins
Назначение: получение списка логинов пользователей на основе списка идентификаторов пользователей

### Основной сценарий 
1. Источник выполняет запрос.
Пример запроса:

```
{
    [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
}
```

2. Выполняется проверка запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется валидация переданных значений в соответствии со следующими правилами ([EC-Validation](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-validation)):

<table>
<tr><th>Параметр</th><th>Описание проверки</th><th>Код ошибки</th></tr>
<tr><td>userIdentityData</td><td>Массив пуст</td><td>validation.Missing</td></tr>
</table>

4. Выполняется выборка записей из таблицы `USERS`, где `USERS.ID IN request.body`.
5. Формируется структура ключ-значение `USER_LOGINS`, где ключ `USERS.ID`, а значение - это соответствующий ключу `USERS.LOGIN`
6. Формируется ответ вызывающей стороне c HTTP status 200 на основе структуры `USER_LOGINS`.
```
{
    data: [
       {
          "user_id": USERS.ID,
          "user_login": USERS.LOGIN
       },
       ...
    ]
}
```

## Проверка эквивалентности паролей
1. Выполняется проверка, что пароли совпадают (Проверка не выполняется ([EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business))):
	* для registration это поля request.body/password и request.body/passwordConfirm
	* для restoreAccessConfirm это поля request.body/newPassword и request.body/repeatedNewPassword
2. Продолжить основной сценарий
	
# Структура и содержание таблиц
## Структура таблицы USERS 
<table>
<tr><th>Название атрибута</th><th>Тип</th><th>Опции</th></tr>
<tr><td>ID</td><td>BIGSERIAL</td><td>PRIMARY KEY</td></tr>
<tr><td>LOGIN</td><td>VARCHAR(24)</td><td>NOT NULL</td></tr>
<tr><td>PASSWORD</td><td>VARCHAR(24)</td><td>NOT NULL</td></tr>
<tr><td>EMAIL</td><td>VARCHAR(100)</td><td>NOT NULL</td></tr>
</table>

## Структура таблицы CONFIRMATION_CODES
<table>
<tr><th>Название атрибута</th><th>Тип</th><th>Опции</th><th>Описание</th></tr>
<tr><td>ID</td><td>BIGSERIAL</td><td>PRIMARY KEY</td><td>Уникальный идентификатор</td></tr>
<tr><td>USER_ID</td><td>BIGINT</td><td>FOREIGN KEY (USERS_ID) REFERENCES USERS(ID)</td><td>Ссылка на пользователя</td></tr>
<tr><td>VALUE</td><td>VARCHAR(64)</td><td>NOT NULL</td><td>Сгенерированный код подтверждения</td></tr>
<tr><td>CREATION_TIME</td><td>TIMESTAMP</td><td>NOT NULL</td><td>Дата и время создания</td></tr>
<tr><td>ACTIVE</td><td>BOOLEAN</td><td>NOT NULL</td><td>Признак активности кода</td></tr>
</table>

## Конфигурационные параметры
<table>
<tr><th>Название атрибута</th><th>Описание</th><th>Значение</th></tr>
<tr><td>COUNT_ROUND</td><td>Количество итераций (rounds), используемых при шифровании</td><td>4</td></tr>
<tr><td>CONFIRMATION_CODE_LIFE_TIME</td><td>Время жизни кода подтверждения. Измеряется в секундах</td><td>300</td></tr>
<tr><td>APPLICATION_URL</td><td>Адрес фронтенд приложения</td><td>Задается во время равертывания приложения на сервере</td></tr>
</table>