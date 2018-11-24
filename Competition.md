## Общие сведения

<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>Техническое название сервиса</td><td>Сompetition</td></tr>
<tr><td>Назначение сервиса</td><td>Микросервис, реализующий работу с игровым счётом пользователя</td></tr>
<tr><td>Транспортный протокол</td><td>HTTP</td></tr>
<tr><td>Тип сервиса</td><td>REST</td></tr>
<tr><td>Кодировка</td><td>UTF-8</td></tr>
<tr><td>Статус</td><td>В разработке</td></tr>
<tr><td>Версия</td><td>1.0.0</td></tr>
</table>

## Протокол
[Сompetition]()

## getScore
Назначение: получение счёта пользователя

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется поиск значения счёта пользователя `SCORE.VALUE` в таблице `SCORE`, где `SCORE.USER_ID == jwt.payload.user_id` (Проверка не выполняется: [EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest))

> jwt.payload.user_id - это параметр jwt-токена, передаваемом в заголовке запроса.

4. Формируется ответ вызывающей стороне c HTTP status 200:
```
{
    "data": SCORE.VALUE
}
```

## getTopPlayers
Назначение: получение списка лидеров

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется поиск записей в таблице `SCORE`, выбирая первые `COUNT_TOP_PLAYERS` (`COUNT_TOP_PLAYERS` - это конфигурационный параметр микросервиса) записей упорядоченных по значению поля `SCORE.VALUE`.
4. Формируется структура данных `TOP_PLAYERS` с атрибутами и значениями в соответствии с таблицей:

<table>
<tr><th>Название атрибута</th><th>Значение</th></tr>
<tr><td>ID</td><td>SCORE.USER_ID</td></tr>
<tr><td>LOGIN</td><td>null</td></tr>
<tr><td>SCORE_VALUE</td><td>SCORE.VALUE</td></tr>
</table>

5. Формируется массив `TOP_PLAYERS_IDS`, состоящий из значений `TOP_PLAYERS.ID`.

6. Выполняется запрос к методу [getUserLogins](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-Authorization#getuserlogins) МкС Authorization для получения значений логинов пользователей в соответствии с идентификаторами, содержащимися в массиве `TOP_PLAYERS_IDS`.

7. Разбирается ответ от сервиса [getUserLogins](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-Authorization#getuserlogins) МкС Authorization и обогащается структура `TOP_PLAYERS` в соответствии со следующей таблицей: 

<table>
<tr><th>Название атрибута</th><th>Значение</th></tr>
<tr><td>ID</td><td>SCORE.USER_ID</td></tr>
<tr><td>LOGIN</td><td>getUserLogins.response.user_login, где getUserLogins.response.user_id == SCORE.USER_ID</td></tr>
<tr><td>SCORE_VALUE</td><td>SCORE.VALUE</td></tr>
</table>

8. Формируется ответ вызывающей стороне c HTTP status 200 на основе структуры `TOP_PLAYERS`:
```
{
    "data": [
        {
           "login": TOP_PLAYERS.LOGIN
           "score": TOP_PLAYERS.SCORE_VALUE
        }
        ...
    ]
}
```

## createScore
Назначение: создание счёта пользователя. Счёт создаётся при регистрации пользователя в системе

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Создаётся сущность `score`([EC-Exception](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-exception)):
<table>
<tr><th>Название атрибута</th><th>Значение</th></tr>
<tr><td>USER_ID</td><td>request.jwt.payload.user_id</td></tr>
<tr><td>VALUE</td><td>0</td></tr>
</table>
4. Формируется ответ вызывающей стороне c HTTP status 201:

```
{
    "data": {
            "succeed": true
    }
}
```

## changeScore
Назначение: изменение значения счёта пользователя

### Основной сценарий 
1. Источник выполняет запрос.

Структура запроса:
<table>
<tr><th>Название атрибута</th><th>Тип</th><th>Обязательность</th>
<tr><td>userId</td><td>Long</td><td>Обязателен</td></tr>
<tr><td>actionCode</td><td>String</td><td>Обязателен</td></tr>
<tr><td>roomCode</td><td>String</td><td>Обязателен</td></tr>
<tr><td>deseaseCode</td><String>Integer</td><td>Не обязателен</td></tr>
<tr><td>time</td><td>DateTime</td><td>Обязателен</td></tr>
</table>

2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется поиск записи в таблице `EVENTS` по данным, содержащимся в теле запроса, где:

`request.body/actionCode == EVENTS.ACTION_CODE`

`request.body/roomCode == EVENTS.ROOM_CODE`

Если в запросе присутствует `request.body/deseaseCode`, тогда:
`request.body/deseaseCode == EVENTS.DESEASE_CODE`

`request.body/deseaseCode BETWEEN EVENTS.START AND EVENTS.FINISH`.
Если событие не найдено ([EC-Validation](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-validation)) с кодом `business.EventNotFound`

4. Выполняется поиск счёта пользователя в таблице `SCORE`, где `SCORE.USER_ID == request.body/userId`. 
Если счёт не найден ([EC-Validation](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-validation)) с кодом `business.ScoreNotFound`
5. Выполняется изменение значение атрибута `SCORE.VALUE` путём прибавления к нему значения `EVENTS.VALUE`, найденного в результате обработки запроса.
6. Выполняется сохранение применённых изменений значений таблицы `SCORE`.
7. Формируется ответ вызывающей стороне c HTTP status 200.
```
{
    "data": {
            "succeed": true
    }
}
```

## Структура таблицы SCORE
<table>
<tr><th>Название атрибута</th><th>Тип</th><th>Опции</th></tr>
<tr><td>ID</td><td>BIGSERIAL</td><td>PRIMARY KEY</td></tr>
<tr><td>USER_ID</td><td>BIGSERIAL</td><td>FOREIGN KEY</td></tr>
<tr><td>VALUE</td><td>INTEGER</td><td>DEFAULT 0</td></tr>
</table>

## Структура таблицы EVENTS
<table>
<tr><th>Название атрибута</th><th>Тип</th><th>Опции</th></tr>
<tr><td>ID</td><td>BIGSERIAL</td><td>PRIMARY KEY</td></tr>
<tr><td>ACTION_CODE</td><td>VARCHAR(255)</td><td>NOT NULL</td></tr>
<tr><td>ROOM_CODE</td><td>VARCHAR(255)</td><td>NOT NULL</td></tr>
<tr><td>DESEASE_CODE</td><td>VARCHAR(255)</td><td>NULL</td></tr>
<tr><td>START</td><td>DATETIME</td><td>NOT NULL</td></tr>
<tr><td>FINISH</td><td>DATETIME</td><td>NOT NULL</td></tr>
<tr><td>VALUE</td><td>INTEGER</td><td>NOT NULL</td></tr>
</table>


## Конфигурационные параметры
<table>
<tr><th>Название атрибута</th><th>Описание</th><th>Значение</th></tr>
<tr><td>COUNT_TOP_PLAYERS</td><td>Количество элементов списка лучших игроков, возвращаемых в ответе на запрос к сервису getTopPlayers</td><td>10</td></tr>
</table>