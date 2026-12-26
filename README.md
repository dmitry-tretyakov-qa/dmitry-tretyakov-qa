## Дмитрий Третьяков · QA Engineer

[**Портфолио**][portfolio]　·　[Telegram](https://t.me/tretyakovdima)　·　[Email](mailto:tretyakovdima1@gmail.com)

Тестирую веб-сервисы, мобильные приложения и Telegram-ботов. Чтобы найти причину сбоя, сопоставляю действия пользователя с запросами API, логами и данными в PostgreSQL.

### Оформление заказа · 26 автотестов

В [баг-репорте][bug] промокод `sale20` вызывает ошибку 500. В учебном проекте проверил, что `sale20` и `SALE20` дают одинаковую скидку. Когда отключил приведение к верхнему регистру, три теста упали.

[22 проверки API][api]　·　[4 проверки логики бота][bot]　·　[Результаты CI][ci]

### Примеры работ

- **Web и Mobile** — [чек-лист интернет-магазина][web] и [баг-репорты с логами][bug]
- **Postman** — [проверка статуса, времени ответа и содержимого каталога][post]
- **SQL** — [поиск заказов без товаров и расхождений в суммах][sql]

<details>
<summary>Стажировка и обучение</summary>

В **In Element** тестировал магазин и админку, проверил более 20 эндпоинтов REST API. Анализировал трафик в Charles Proxy, искал ошибки в Kibana и оформлял дефекты в Yandex Tracker.

[Стажировка](./internshipENG.png) · [Сертификат 1](./Certificate1.png) · [Сертификат 2](./Certificate2.png) · [Диплом](./Diplom1.png)

</details>

[portfolio]: https://github.com/dmitry-tretyakov-qa/qa-portfolio
[ci]: https://github.com/dmitry-tretyakov-qa/qa-portfolio/actions
[bug]: https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/01-test-documentation/bug-reports.md
[web]: https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/01-test-documentation/checklist-ecommerce.md
[post]: https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/02-api-testing-postman/collection-sample.json
[sql]: https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/03-sql-queries/queries.sql
[api]: https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/04-automation/api.test.mjs
[bot]: https://github.com/dmitry-tretyakov-qa/qa-portfolio/blob/main/04-automation/bot.test.mjs
