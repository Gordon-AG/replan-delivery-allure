# Card Delivery Replan — Allure Report (ДЗ 4.1. Allure)

Автотесты формы заказа доставки карты с проверкой перепланирования встречи и интеграцией отчётов **Allure** через слушатель `AllureSelenide`.

## Технологии

- Java 11
- Gradle 8.14.6
- Selenide 6.19.1
- Allure Selenide 2.27.0 
- JUnit Jupiter 5.10.2
- Lombok 1.18.30
- Faker 1.0.2 

## Сценарий

1. Регистрация слушателя `AllureSelenide` перед запуском тестов (`@BeforeAll`) и снятие после (`@AfterAll`).
2. Заполнение формы доставки карты через `DataGenerator`
3. Проверка успешного планирования встречи.
4. Повторная отправка формы с новой датой и появление уведомления `replan-notification`.
5. Подтверждение перепланирования по кнопке «Перепланировать» и проверка обновления даты в `success-notification`.

## Локальный запуск

1. Запустить SUT (в отдельном окне терминала из корня проекта):

```powershell
java -jar artifacts/app-replan-delivery.jar
```

2. Запустить тесты:

```powershell
.\gradlew.bat clean test
```

3. Сформировать и открыть отчёт Allure:

```powershell
.\gradlew.bat allureServe
```

## Отчёт Allure

<img width="1070" height="655" alt="image" src="https://github.com/user-attachments/assets/0fee46c1-a4e8-48ba-bfb9-4c1630264bf5" />

<img width="1083" height="1215" alt="image" src="https://github.com/user-attachments/assets/5b1c171f-ce9a-479f-9f9d-bf8b66dc5d35" />
