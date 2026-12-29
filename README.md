# API Testing: Restful-Booker (Postman)

**English summary.** Manual and scripted API testing of the Restful-Booker hotel booking API in Postman. The project includes a test plan, 32 test cases (positive, negative, boundary values, equivalence classes), a Postman collection with 60 automated checks (status codes, JSON fields, data types, response time), 7 basic API security checks (no token, fake token, very long input, XSS/SQL special characters, wrong HTTP method, access to another user's booking) and 5 bug reports with severity and priority.

---

## О проекте

Учебный проект по тестированию API. Объект — [Restful-Booker](https://restful-booker.herokuapp.com), открытый API для бронирования номеров в отеле, который специально сделан для практики тестировщиков и содержит ошибки.

**Что сделано:**
- [Тест-план](test-plan.md): что тестируем, техники, риски, критерии.
- [32 тест-кейса](test-cases.md): позитивные, негативные, граничные значения, классы эквивалентности, безопасность. Полная таблица с шагами: [test-cases.xlsx](test-cases.xlsx), [test-cases.csv](test-cases.csv).
- [Коллекция Postman](postman/Restful-Booker.postman_collection.json): 32 запроса, 60 автоматических проверок.
- [Окружение Postman](postman/Restful-Booker.postman_environment.json): переменные `baseUrl`, `token`, `bookingid` и другие.
- [5 баг-репортов](bug-reports.md) с шагами, ожидаемым и фактическим результатом, Severity и Priority.

## Результаты прогона

| Показатель | Значение |
|---|---|
| Запросов | 32 |
| Проверок (assertions) | 60 |
| Прошло | 47 |
| Упало | 13 (все связаны с найденными багами) |
| Найдено багов | 5 (3 Major, 2 Minor) + 1 замечание по безопасности |

Скриншот прогона: [screenshots/runner-result.png](screenshots/runner-result.png)

## Найденные баги

| ID | Описание | Severity |
|---|---|---|
| BUG-01 | Создание брони без обязательного поля возвращает 500 вместо 400 | Major |
| BUG-02 | Неверный пароль возвращает 200 OK вместо 401 | Major |
| BUG-03 | Принимаются отрицательная цена, цена текстом и выезд раньше заезда | Major |
| BUG-04 | DELETE возвращает 201, несуществующий id даёт 405 вместо 404 | Minor |
| BUG-05 | Нет ограничения длины имени, HTML-теги сохраняются как есть | Minor |

## Что проверяют тесты

Каждый запрос в коллекции содержит проверки на вкладке **Tests**, например:

```javascript
pm.test("Статус-код 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Время ответа меньше 3000 мс", function () {
    pm.expect(pm.response.responseTime).to.be.below(3000);
});
```

Токен и id бронирования сохраняются в переменные окружения и используются в следующих запросах (`pm.environment.set`).

## Структура коллекции

| Папка | Что внутри |
|---|---|
| 00 Подготовка | Проверка, что API работает; получение токена |
| 01 Позитивные проверки | Создание, чтение, поиск, PUT, PATCH, Basic-авторизация |
| 02 Граничные значения | Цена 0 и −1, имя из 1 буквы, даты |
| 03 Негативные проверки | Неверный пароль, нет полей, неверный тип, несуществующий id |
| 04 Безопасность | Без токена, поддельный токен, длинная строка, XSS и SQL, неверный метод, чужая бронь |
| 05 Удаление | Удаление и проверка, что бронь исчезла |

## Как запустить

1. Скачать файлы из папки `postman`.
2. В Postman нажать **Import** и выбрать оба файла.
3. Справа вверху выбрать окружение **Restful-Booker**.
4. Открыть коллекцию, нажать **Run** и запустить все запросы по порядку.

## Инструменты
Postman · JavaScript (тесты Postman) · Excel · GitHub
