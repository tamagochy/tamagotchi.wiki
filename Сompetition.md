## Общие сведения

<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>Техническое название сервиса</td><td>Authorization</td></tr>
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
3. Выполняется поиск значения счёта пользователя `SCORE.VALUE` в таблице `SCORE`, где `SCORE.USER_ID == jwt.payload.user_id` (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.UserNotFound))

> jwt.payload.user_id - это параметр jwt-токена, передаваемом в заголовке запроса.

4. Формируется ответ вызывающей стороне c HTTP status 200:
```
{
    "data": {
        "score": SCORE.VALUE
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

## Заполнение таблицы SCORE
<table>
<tr><th>Название атрибута</th><th>Значение</th></tr>
<tr><td>ID</td><td>1</td></tr>
<tr><td>USER_ID</td><td>1</td></tr>
<tr><td>VALUE</td><td>100</td></tr>
</table>