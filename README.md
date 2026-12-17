# Роман Пальцев

**Python Backend Developer**

Разрабатываю веб-приложения на Django и Flask, проектирую модели данных и интегрирую внешние REST API. Рассматриваю стажировки и вакансии уровня Junior.

[Telegram](https://t.me/roman_paltsev) · [roman.palcev@gmail.com](mailto:roman.palcev@gmail.com)

## Избранные проекты

### [Мониторинг баланса Рег.облако](https://github.com/romanpaltsev/regcloud-balance-alert)

Сервис проверяет баланс через API и предупреждает, когда пора пополнить счёт. Для почты и Telegram настроил [независимую отправку уведомлений][alerts]. Если почта недоступна, бот продолжает присылать напоминания.

`Python` `Docker Compose` `GitHub Actions`

### [Блог на Flask](https://github.com/romanpaltsev/flask-blog)

Разработал редактор статей с проверкой полей и CSRF-защитой форм. [Тесты][blog-tests] проверяют, что пустая форма не создаёт запись, а GET-запрос не удаляет статью.

`Flask` `SQLAlchemy` `PostgreSQL` `pytest`

### [Социальная сеть на Django](https://github.com/romanpaltsev/social-network)

Реализовал вход по логину или адресу электронной почты и общую ленту публикаций. Редактировать и удалять запись может [только её автор][post-permissions].

`Django` `SQLite`

---

Сейчас изучаю Django REST Framework для разработки API, а также Celery и RabbitMQ для фоновых задач.

[alerts]: https://github.com/romanpaltsev/regcloud-balance-alert/blob/8d9617d7d5e5a1a6f6f403b248b21f9f08e30d77/monitor.py#L347-L367
[blog-tests]: https://github.com/romanpaltsev/flask-blog/blob/ed1c639f95aa5b01ba9b588c504080b1c502fa1b/tests/test_posts.py#L46-L108
[post-permissions]: https://github.com/romanpaltsev/social-network/blob/0a9a294ae49bb1a4f70353331857d45d8b7e90a5/posts/views.py#L66-L94
