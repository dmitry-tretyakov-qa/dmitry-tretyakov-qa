# Дмитрий Третьяков　·　QA Engineer

**Web　/　Mobile　/　REST API　/　Telegram Mini Apps**

[![Portfolio](https://img.shields.io/badge/QA_PORTFOLIO-115E59?style=for-the-badge)](https://github.com/dmitry-tretyakov-qa/qa-portfolio) [![Telegram](https://img.shields.io/badge/Telegram-0369A1?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/tretyakovdima)　[tretyakovdima1@gmail.com](mailto:tretyakovdima1@gmail.com)

Тестирую интернет-магазины, ботов и Mini Apps. Если оформление заказа зависает, смотрю, какой запрос ушёл с клиента, что вернул API и сохранился ли заказ в базе. Так можно отделить ошибку интерфейса от сбоя на сервере и проверить риск повторного заказа.

## Из баг-репорта в автотест

> Покупатель ввёл `sale20` вместо `SALE20`. Сервер вернул 500, а на экране остался индикатор загрузки.

В [учебном проекте](https://github.com/dmitry-tretyakov-qa/qa-portfolio) воспроизвёл логику скидки и проверил, что при любом регистре кода сумма снижается с 1 000 до 800 ₽. В сценарии бота отдельно проверил, что опечатку можно исправить и два чата не влияют друг на друга.

[Баг-репорт](https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/01-test-documentation/bug-reports.md)　→　[22 проверки API](https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/04-automation/api.test.mjs)　→　[4 проверки логики бота](https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/04-automation/bot.test.mjs)　→　[CI](https://github.com/dmitry-tretyakov-qa/qa-portfolio/actions)

## Примеры работ

| Задача | Инструменты | Материал |
|---|---|---|
| Проверить путь покупателя на разных экранах | DevTools · Charles Proxy | [Чек-лист](https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/01-test-documentation/checklist-ecommerce.md) |
| Проверить выдачу каталога | Postman · REST · JSON | [Коллекция](https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/02-api-testing-postman/collection-sample.json) |
| Найти заказы без товаров и расхождения в суммах | SQL · PostgreSQL | [Запросы](https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/03-sql-queries/queries.sql) |

На стажировке в **In Element** тестировал веб-версию магазина, мобильный интерфейс и админку. Проверил более 20 эндпоинтов REST API, работал с логами в Kibana и оформлял дефекты в Yandex Tracker.

<details>
<summary>Стажировка и обучение</summary>

[Стажировка](./internshipENG.png) · [Сертификат 1](./Certificate1.png) · [Сертификат 2](./Certificate2.png) · [Диплом](./Diplom1.png)

</details>
