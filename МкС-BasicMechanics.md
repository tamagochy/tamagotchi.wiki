* [Общие сведения](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D1%81%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F)
* [Протокол](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%9F%D1%80%D0%BE%D1%82%D0%BE%D0%BA%D0%BE%D0%BB)
* [Описание методов в микросервисе](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BC%D0%B5%D1%82%D0%BE%D0%B4%D0%BE%D0%B2-%D0%B2-%D0%BC%D0%B8%D0%BA%D1%80%D0%BE%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%B5)
  * [getcurrent](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#getcurrent)
  * [create](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#create)
  * [feed](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#feed)
  * [sleep](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#sleep)
  * [treat](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#treat)
  * [play](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#play)
  * [getActions](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#getActions)
  * [getSchedule](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#getSchedule)
  * [Получение текущего питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%B5%D0%BA%D1%83%D1%89%D0%B5%D0%B3%D0%BE-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0)
  * [Алгоритм по применению расписания](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC-%D0%BF%D0%BE-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D1%8E-%D1%80%D0%B0%D1%81%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D1%8F)
  * [Альтернативные сценарии](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%90%D0%BB%D1%8C%D1%82%D0%B5%D1%80%D0%BD%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B5-%D1%81%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8)
    * [AC-1: Питомец покидает пользователя](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-1-%D0%9F%D0%B8%D1%82%D0%BE%D0%BC%D0%B5%D1%86-%D0%BF%D0%BE%D0%BA%D0%B8%D0%B4%D0%B0%D0%B5%D1%82-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F)
    * [AC-2: Повышаемый показатель = 100](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-2-%D0%9F%D0%BE%D0%B2%D1%8B%D1%88%D0%B0%D0%B5%D0%BC%D1%8B%D0%B9-%D0%BF%D0%BE%D0%BA%D0%B0%D0%B7%D0%B0%D1%82%D0%B5%D0%BB%D1%8C--100)
    * [AC-3: Суммарный показатель больше возможного](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-3-%D0%A1%D1%83%D0%BC%D0%BC%D0%B0%D1%80%D0%BD%D1%8B%D0%B9-%D0%BF%D0%BE%D0%BA%D0%B0%D0%B7%D0%B0%D1%82%D0%B5%D0%BB%D1%8C-%D0%B1%D0%BE%D0%BB%D1%8C%D1%88%D0%B5-%D0%B2%D0%BE%D0%B7%D0%BC%D0%BE%D0%B6%D0%BD%D0%BE%D0%B3%D0%BE)
	* [AC-4: Не найдено ни одно событие](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-4-%D0%9D%D0%B5-%D0%BD%D0%B0%D0%B9%D0%B4%D0%B5%D0%BD%D0%BE-%D0%BD%D0%B8-%D0%BE%D0%B4%D0%BD%D0%BE-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B5)
* [Структура и содержание таблиц](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%A1%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%B8-%D1%81%D0%BE%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86)
  * [Структура таблицы PETS](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%A1%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B-pets)
  * [Структура таблицы SCHEDULE_ITEMS](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%A1%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B-schedule_items)
  * [Структура таблицы ACTIONS](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%A1%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B-actions)


# Общие сведения
<table>
<tr><th>Параметр</th><th>Описание</th></tr>
<tr><td>Техническое название сервиса</td><td>BasicMechanics</td></tr>
<tr><td>Назначение сервиса</td><td>Микросервис, реализующий уход за питомцем</td></tr>
<tr><td>Транспортный протокол</td><td>HTTP</td></tr>
<tr><td>Тип сервиса</td><td>REST</td></tr>
<tr><td>Кодировка</td><td>UTF-8</td></tr>
<tr><td>Статус</td><td>Согласован</td></tr>
<tr><td>Версия</td><td>1.0.3</td></tr>
</table>

# Протокол
[basic-mechanics](https://github.com/tamagochy/tamagotchi/blob/master/swagger/v1/basic-mechanics.yaml)

# Описание методов в микросервисе
## getCurrent
Назначение: Получить информацию о питомце

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется [получение текущего питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%B5%D0%BA%D1%83%D1%89%D0%B5%D0%B3%D0%BE-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0)
4. Формируется ответ вызывающей стороне c HTTP status 200 ([Формирование ответа о состоянии питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%A4%D0%BE%D1%80%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BE%D1%82%D0%B2%D0%B5%D1%82%D0%B0-%D0%BE-%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D0%B8-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0))
5. Основной сценарий завершается

## create
Назначение: Создать нового питомца

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется валидация переданных значений в соответствии со следующими правилами ([EC-Validation](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-validation)):
<table>
<tr><th>Параметр</th><th>Описание проверки</th><th>Код ошибки</th></tr>
<tr><td>name</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>name</td><td>Значение не превышает 100 символов</td><td>validation.Incorrect</td></tr>
</table>

4. Выполняется проверка, что у пользователя нет еще одного питомца (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.PetAlreadyExist):
  * PETS.STATUS = ACTIVE или PETS.STATUS = SLEEP

5. Создается новая сущность pet ([EC-Exception](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-exception)):

<table>
<tr><th>Атрибут</th><th>Значение</th></tr>
<tr><td>NAME</td><td>Значение request.body/name</td></tr>
<tr><td>OWNER_ID</td><td>Значение request.header/jwt.payload.user_id</td></tr>
<tr><td>HEALTH</td><td>100</td></tr>
<tr><td>HUNGER</td><td>100</td></tr>
<tr><td>REST</td><td>100</td></tr>
<tr><td>MOOD</td><td>100</td></tr>
<tr><td>LAST_HEALTH_INCREASE_TIME</td><td>Текущая дата и время</td></tr>
<tr><td>LAST_HUNGER_INCREASE_TIME</td><td>Текущая дата и время</td></tr>
<tr><td>LAST_REST_INCREASE_TIME</td><td>Текущая дата и время</td></tr>
<tr><td>LAST_MOOD_INCREASE_TIME</td><td>Текущая дата и время</td></tr>
<tr><td>CREATE_TIME</td><td>Текущая дата и время</td></tr>
<tr><td>LAST_SCHEDULE_APPLY_TIME</td><td>Текущая дата и время</td></tr>
<tr><td>STATUS</td><td>ACTIVE</td></tr>
</table>

6. Случайным образом выбирается один из трех показателей (HEALTH, HUNGER, MOOD) и снижается до минимального значения (25%)
7. После чего сущность добавляется в таблицу PETS
8. Формируется ответ вызывающей стороне c HTTP status 201([Формирование ответа о состоянии питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%A4%D0%BE%D1%80%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BE%D1%82%D0%B2%D0%B5%D1%82%D0%B0-%D0%BE-%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D0%B8-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0))
9. Основной сценарий завершается


## feed
Назначение: Повысить показатель "Питание"

### Основной сценарий
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется [получение текущего питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%B5%D0%BA%D1%83%D1%89%D0%B5%D0%B3%D0%BE-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0)
4. Выполняется проверка, что питомец не спит (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.PetNotAvailable):
  * PETS.STATUS != SLEEP
5. Выполняется проверка повышаемого показателя ([AC-2](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-2-%D0%9F%D0%BE%D0%B2%D1%8B%D1%88%D0%B0%D0%B5%D0%BC%D1%8B%D0%B9-%D0%BF%D0%BE%D0%BA%D0%B0%D0%B7%D0%B0%D1%82%D0%B5%D0%BB%D1%8C--100))
6. Выполняется повышение показателя:
* PETS.HUNGER повышается на 25;
* PETS.LAST_HUNGER_INCREASE_TIME устанавливается текущее время;
7. Формируется ответ вызывающей стороне c HTTP status 200 ([Формирование ответа о состоянии питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%A4%D0%BE%D1%80%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BE%D1%82%D0%B2%D0%B5%D1%82%D0%B0-%D0%BE-%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D0%B8-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0))
8. Основной сценарий завершается

## sleep
Назначение: Повысить показатель "Сон"

### Основной сценарий
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется [получение текущего питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%B5%D0%BA%D1%83%D1%89%D0%B5%D0%B3%D0%BE-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0)
4. Выполняется проверка, что питомец не спит (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.PetNotAvailable):
  * PETS.STATUS != SLEEP
5. Выполняется проверка повышаемого показателя ([AC-2](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-2-%D0%9F%D0%BE%D0%B2%D1%8B%D1%88%D0%B0%D0%B5%D0%BC%D1%8B%D0%B9-%D0%BF%D0%BE%D0%BA%D0%B0%D0%B7%D0%B0%D1%82%D0%B5%D0%BB%D1%8C--100))
6. Выполняется повышение показателя:
* PETS.SLEEP устанавливается 100;
* PETS.LAST_REST_INCREASE_TIME устанавливается текущее время;
* PETS.STATUS устанавливается SLEEP;
7. Формируется ответ вызывающей стороне c HTTP status 200 ([Формирование ответа о состоянии питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%A4%D0%BE%D1%80%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BE%D1%82%D0%B2%D0%B5%D1%82%D0%B0-%D0%BE-%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D0%B8-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0))
8. Основной сценарий завершается

## treat
Назначение: Повысить показатель "Здоровье"

### Основной сценарий
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется [получение текущего питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%B5%D0%BA%D1%83%D1%89%D0%B5%D0%B3%D0%BE-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0)
4. Выполняется проверка, что питомец не спит (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.PetNotAvailable):
  * PETS.STATUS != SLEEP
5. Выполняется проверка повышаемого показателя ([AC-2](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-2-%D0%9F%D0%BE%D0%B2%D1%8B%D1%88%D0%B0%D0%B5%D0%BC%D1%8B%D0%B9-%D0%BF%D0%BE%D0%BA%D0%B0%D0%B7%D0%B0%D1%82%D0%B5%D0%BB%D1%8C--100))
6. Выполняется повышение показателя:
* PETS.HEALTH устанавливается 100;
* PETS.LAST_HEALTH_INCREASE_TIME устанавливается текущее время;
7. Формируется ответ вызывающей стороне c HTTP status 200 ([Формирование ответа о состоянии питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%A4%D0%BE%D1%80%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BE%D1%82%D0%B2%D0%B5%D1%82%D0%B0-%D0%BE-%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D0%B8-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0))
8. Основной сценарий завершается

## play
Назначение: Повысить показатель "Настроение"

### Основной сценарий 
1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется валидация переданных значений в соответствии со следующими правилами ([EC-Validation](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-validation))
<table>
<tr><th>Параметр</th><th>Описание проверки</th><th>Код ошибки</th></tr>
<tr><td>action</td><td>Поле передано в запросе</td><td>validation.Missing</td></tr>
<tr><td>action</td><td>Значение соответствует списку возможных значений из ACTIONS.CODE</td><td>validation.Incorrect</td></tr>
</table>

4. Выполняется [получение текущего питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%B5%D0%BA%D1%83%D1%89%D0%B5%D0%B3%D0%BE-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0)
5. Выполняется проверка, что питомец не спит (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.PetNotAvailable):
  * PETS.STATUS != SLEEP
6. Выполняется проверка повышаемого показателя ([AC-2](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-2-%D0%9F%D0%BE%D0%B2%D1%8B%D1%88%D0%B0%D0%B5%D0%BC%D1%8B%D0%B9-%D0%BF%D0%BE%D0%BA%D0%B0%D0%B7%D0%B0%D1%82%D0%B5%D0%BB%D1%8C--100))
7. Выполняется повышение показателя:
*  PETS.MOOD увеличивается в зависимости от ACTIONS.CODE на ACTIONS.VALUE ([AC-3](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-3-%D0%A1%D1%83%D0%BC%D0%BC%D0%B0%D1%80%D0%BD%D1%8B%D0%B9-%D0%BF%D0%BE%D0%BA%D0%B0%D0%B7%D0%B0%D1%82%D0%B5%D0%BB%D1%8C-%D0%B1%D0%BE%D0%BB%D1%8C%D1%88%D0%B5-%D0%B2%D0%BE%D0%B7%D0%BC%D0%BE%D0%B6%D0%BD%D0%BE%D0%B3%D0%BE));
* PETS.LAST_MOOD_INCREASE_TIME устанавливается текущее время;
8. Формируется ответ вызывающей стороне c HTTP status 200 ([Формирование ответа о состоянии питомца](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%A4%D0%BE%D1%80%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BE%D1%82%D0%B2%D0%B5%D1%82%D0%B0-%D0%BE-%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D0%B8-%D0%BF%D0%B8%D1%82%D0%BE%D0%BC%D1%86%D0%B0))
9. Основной сценарий завершается

## getActions
Назначение: Получение списка действий

1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется запрос на получение списка возможных действий из ACTIONS ([EC-Exception](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-exception))
4. Формируется ответ вызывающей стороне c HTTP status 200:
```
{
    "data": [
        {
            "code": ACTIONS.CODE,
            "description": ACTIONS.DESCRIPTION,
            "value": ACTIONS.VALUE
        }
    ]
}
```
5. Основной сценарий завершается

## getSchedule
Назначение: Получение расписания

1. Источник выполняет запрос.
2. Выполняется проверка параметров запроса на соответствие протоколу ([EC-BadRequest](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-badrequest)).
3. Выполняется запрос на получение расписания из SCHEDULE_ITEMS ([EC-Exception](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-exception))
4. Формируется ответ вызывающей стороне c HTTP status 200:
```
{
    "data": [
        {
            "description": SCHEDULE_ITEMS.DESCRIPTION,
            "time": SCHEDULE_ITEMS.TIME
        }
    ]
}
```
5. Основной сценарий завершается

## Получение текущего питомца
1. Выполняется проверка, что хотя бы один питомец в любом статусе присутствует у пользователя (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.PetNotExists) 
* PETS.OWNER_ID = jwt.payload.user_id
2. Выполняется проверка, что питомец доступен для ухода (Проверка не выполняется: [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.PetNotFound):
  * PETS.STATUS = ACTIVE или PETS.STATUS = SLEEP
3. Для найденного питомца выполняется [Алгоритм по применению расписания](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC-%D0%BF%D0%BE-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D1%8E-%D1%80%D0%B0%D1%81%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D1%8F)

## Алгоритм по применению расписания
1. Выполняется проверка, что питомец не достиг критических показателей, чтобы покинуть пользователя ([AC-1](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-1-%D0%9F%D0%B8%D1%82%D0%BE%D0%BC%D0%B5%D1%86-%D0%BF%D0%BE%D0%BA%D0%B8%D0%B4%D0%B0%D0%B5%D1%82-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F))
  * Текущее время - MINTIME(PETS.LAST_HUNGER_INCREASE_TIME, PETS.LAST_HEALTH_INCREASE_TIME, PETS.LAST_REST_INCREASE_TIME, PETS.LAST_MOOD_INCREASE_TIME) < 1 суток
2. Выбирается список событий, для которых SCHEDULE_ITEMS.TIME удовлетворяет условиям ([AC-4](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#ac-4-%D0%9D%D0%B5-%D0%BD%D0%B0%D0%B9%D0%B4%D0%B5%D0%BD%D0%BE-%D0%BD%D0%B8-%D0%BE%D0%B4%D0%BD%D0%BE-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B5)):
* \> PETS.LAST_SCHEDULE_APPLY_TIME
* <= Текущее время
3. Выполняется обновление показателей:
  * Обновляется статус у питомца PETS.STATUS = ACTIVE, если PETS.STATUS = SLEEP И SCHEDULE_ITEMS.IS_BEGINNING_OF_DAY = TRUE
  * Снижаются показатели в соответствии с расписанием SCHEDULE_ITEMS:
    * Показатель PETS.HUNGER снижается, если SCHEDULE_ITEMS.IS_DECREASE_HUNGER = TRUE
    * Показатель PETS.MOOD снижается, если SCHEDULE_ITEMS.IS_DECREASE_MOOD = TRUE
    * Показатель PETS.REST снижается, если SCHEDULE_ITEMS.IS_DECREASE_REST = TRUE
    * Показатель PETS.HEALTH снижается с вероятностью 50%, если SCHEDULE_ITEMS.IS_BEGINNING_OF_DAY = TRUE
4. В таблице PETS обновляется текущий экземпляр, устанавливается PETS.LAST_SCHEDULE_APPLY_TIME = Текущие дата и время
5. Сохраняем текущий экземпляр в PETS
6. Продолжить основной сценарий

## Альтернативные сценарии
### AC-1: Питомец покидает пользователя
1. В таблице PETS обновляется текущий экземпляр, устанавливается PETS.STATUS = LEAVE
2. Формируется ответ вызывающей стороне [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.PetNotFound
3. Основной сценарий завершается

### AC-2: Повышаемый показатель = 100
1. Формируется ответ вызывающей стороне [EC-Business](https://github.com/tamagochy/tamagotchi/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8#ec-business) с code = business.IndicatorFull
2. Сценарий завершается

### AC-3: Суммарный показатель больше возможного
1. Значение повышаемого показателя устанавливается = 100
2. Продолжается основной сценарий

### AC-4: Не найдено ни одно событие
1. [Алгоритм](https://github.com/tamagochy/tamagotchi/wiki/%D0%9C%D0%BA%D0%A1-BasicMechanics#%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC-%D0%BF%D0%BE-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D1%8E-%D1%80%D0%B0%D1%81%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D1%8F) завершается
2. Продолжается основной сценарий

##  Формирование ответа о состоянии питомца
```
{
    "data": {
        "name": PETS.NAME,
        "health": PETS.HEALTH,
        "hunger": PETS.HUNGER,
        "rest": PETS.REST,
        "mood": PETS.MOOD,
        "active": значение true, если PETS.STATUS = ACTIVE, иначе false
    }
}
```

# Структура и содержание таблиц
## Структура таблицы PETS 
<table>
<tr><th>Название атрибута</th><th>Тип</th><th>Опции</th></tr>
<tr><td>ID</td><td>BIGSERIAL</td><td>PRIMARY KEY</td></tr>
<tr><td>NAME</td><td>varchar(100)</td><td>NOT NULL</td></tr>
<tr><td>OWNER_ID</td><td>int</td><td>NOT NULL</td></tr>
<tr><td>HEALTH</td><td>int</td><td>NOT NULL</td></tr>
<tr><td>HUNGER</td><td>int</td><td>NOT NULL</td></tr>
<tr><td>REST</td><td>int</td><td>NOT NULL</td></tr>
<tr><td>MOOD</td><td>int</td><td>NOT NULL</td></tr>
<tr><td>LAST_HEALTH_INCREASE_TIME</td><td>TIMESTAMP</td><td>NOT NULL</td></tr>
<tr><td>LAST_HUNGER_INCREASE_TIME</td><td>TIMESTAMP</td><td>NOT NULL</td></tr>
<tr><td>LAST_REST_INCREASE_TIME</td><td>TIMESTAMP</td><td>NOT NULL</td></tr>
<tr><td>LAST_MOOD_INCREASE_TIME</td><td>TIMESTAMP</td><td>NOT NULL</td></tr>
<tr><td>CREATE_TIME</td><td>TIMESTAMP</td><td>NOT NULL</td></tr>
<tr><td>LAST_SCHEDULE_APPLY_TIME</td><td>TIMESTAMP</td><td>NOT NULL</td></tr>
<tr><td>STATUS</td><td>varchar(10)</td><td>NOT NULL</td></tr>
</table>

### Список возможных значений STATUS
<table>
<tr><th>Статус</th><th>Описание</th></tr>
<tr><td>ACTIVE</td><td>Питомец готов для ухода</td></tr>
<tr><td>SLEEP</td><td>Питомец спит</td></tr>
<tr><td>LEAVE</td><td>Питомец покинул пользователя</td></tr>
</table>

## Структура таблицы SCHEDULE_ITEMS
<table>
<tr><th>Название атрибута</th><th>Тип</th><th>Опции</th></tr>
<tr><td>ID</td><td>BIGSERIAL</td><td>PRIMARY KEY</td></tr>
<tr><td>TIME</td><td>TIME</td><td>NOT NULL</td></tr>
<tr><td>DESCRIPTION</td><td>varchar(50)</td><td>NOT NULL</td></tr>
<tr><td>IS_BEGINNING_OF_DAY</td><td>BOOLEAN</td><td>NOT NULL</td></tr>
<tr><td>IS_DECREASE_HUNGER</td><td>BOOLEAN</td><td>NOT NULL</td></tr>
<tr><td>IS_DECREASE_REST</td><td>BOOLEAN</td><td>NOT NULL</td></tr>
<tr><td>IS_DECREASE_MOOD</td><td>BOOLEAN</td><td>NOT NULL</td></tr>
</table>

### Заполнение таблицы SCHEDULE_ITEMS
<table>
<tr><th>TIME</th><th>DESCRIPTION</th><th>IS_BEGINNING_OF_DAY</th><th>IS_DECREASE_HUNGER</th><th>IS_DECREASE_REST</th><th>IS_DECREASE_MOOD</th></tr>
<tr><td>06:00:00</td><td>начало дня, персонаж просыпается</td><td>TRUE</td><td>FALSE</td><td>FALSE</td><td>FALSE</td></tr>
<tr><td>09:00:00</td><td>первый приём пищи (завтрак)</td><td>FALSE</td><td>TRUE</td><td>FALSE</td><td>FALSE</td></tr>
<tr><td>10:00:00</td><td>первое игровое занятие</td><td>FALSE</td><td>FALSE</td><td>FALSE</td><td>TRUE</td></tr>
<tr><td>13:00:00</td><td>второй приём пищи (обед)</td><td>FALSE</td><td>TRUE</td><td>FALSE</td><td>FALSE</td></tr>
<tr><td>17:00:00</td><td>третий приём пищи (полдник)</td><td>FALSE</td><td>TRUE</td><td>FALSE</td><td>FALSE</td></tr>
<tr><td>18:00:00</td><td>второе игровое занятие</td><td>FALSE</td><td>FALSE</td><td>FALSE</td><td>TRUE</td></tr>
<tr><td>20:00:00</td><td>четвёртый приём пищи (ужин)</td><td>FALSE</td><td>TRUE</td><td>FALSE</td><td>FALSE</td></tr>
<tr><td>21:00:00</td><td>конец дня, персонаж отправляется на отдых</td><td>FALSE</td><td>FALSE</td><td>TRUE</td><td>FALSE</td></tr>
</table>

## Структура таблицы ACTIONS
<table>
<tr><th>Название атрибута</th><th>Тип</th><th>Опции</th></tr>
<tr><td>ID</td><td>BIGSERIAL</td><td>PRIMARY KEY</td></tr>
<tr><td>CODE</td><td>varchar(20)</td><td>PRIMARY KEY</td></tr>
<tr><td>DESCRIPTION</td><td>varchar(100)</td><td>NOT NULL</td></tr>
<tr><td>VALUE</td><td>int</td><td>NOT NULL</td></tr>
</table>

### Заполнение таблицы ACTIONS
<table>
<tr><th>CODE</th><th>DESCRIPTION</th><th>VALUE</th></tr>
<tr><td>brush</td><td>Почесать питомца</td><td>25</td></tr>
<tr><td>takePicture</td><td>Сфотографировать питомца</td><td>50</td></tr>
<tr><td>playBall</td><td>Поиграть в мяч</td><td>75</td></tr>
<tr><td>playTicTacToe</td><td>Поиграть в крестики-нолики</td><td>75</td></tr>
</table>