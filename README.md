<p align="center">
  <picture>
    <source media="(max-width: 720px)" srcset="./assets/cover-mobile.png">
    <img src="./assets/cover.png" width="100%" alt="Роман Пальцев — Python Backend Developer">
  </picture>
</p>

**Привет, я Роман! 👋** Пишу бэкенд на Python. Когда вы нажимаете «Опубликовать», мой код проверяет данные, сохраняет запись и выводит её в ленту. Иногда он пишет первым — напоминает в Telegram, что пора пополнить счёт в облаке.

<p align="center">
  Рассматриваю стажировки и вакансии <strong>Junior Python Developer</strong>.
</p>

<p align="center">
  <a href="https://t.me/roman_paltsev"><img src="./assets/telegram.png" width="99" alt="Telegram · @roman_paltsev" title="@roman_paltsev"></a>
  <a href="mailto:roman.palcev@gmail.com"><img src="./assets/email.png" width="187" alt="Написать на roman.palcev@gmail.com" title="roman.palcev@gmail.com"></a>
</p>

## Технологии

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/backend-dark.png">
    <img src="./assets/backend.png" width="328" alt="Python, Django, Flask, PostgreSQL">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/tools-dark.png">
    <img src="./assets/tools.png" width="328" alt="SQLite, Docker, pytest, Git">
  </picture>
</p>

Изучаю Django REST Framework для создания API, а также Celery и RabbitMQ для фоновых задач.

## Избранные проекты

<a href="https://github.com/romanpaltsev/regcloud-balance-alert"><img align="right" src="./assets/alert.png" width="15%" alt="Сервер с колокольчиком"></a>

### [Мониторинг баланса Рег.облако](https://github.com/romanpaltsev/regcloud-balance-alert)

Сервис проверяет баланс через API и предупреждает, когда остаток ниже заданного порога. При сбое почты [уведомления в Telegram][alerts] продолжают приходить. Команда `/balance` показывает текущий остаток.

`Python` `Docker Compose` `GitHub Actions`

<a href="https://github.com/romanpaltsev/flask-blog"><img align="right" src="./assets/blog.png" width="15%" alt="Блокнот с карандашом"></a>

### [Блог на Flask](https://github.com/romanpaltsev/flask-blog)

Разработал редактор статей с проверкой полей и CSRF-защитой форм. [Тесты][blog-tests] проверяют, что пустая форма не создаёт запись, а GET-запрос не удаляет статью.

`Flask` `SQLAlchemy` `PostgreSQL` `pytest`

<a href="https://github.com/romanpaltsev/social-network"><img align="right" src="./assets/social.png" width="15%" alt="Диалог пользователей"></a>

### [Социальная сеть на Django](https://github.com/romanpaltsev/social-network)

Реализовал вход по логину или адресу электронной почты и общую ленту публикаций. Редактировать и удалять запись может [только её автор][post-permissions].

`Django` `SQLite`

[alerts]: https://github.com/romanpaltsev/regcloud-balance-alert/blob/8d9617d7d5e5a1a6f6f403b248b21f9f08e30d77/monitor.py#L347-L367
[blog-tests]: https://github.com/romanpaltsev/flask-blog/blob/ed1c639f95aa5b01ba9b588c504080b1c502fa1b/tests/test_posts.py#L46-L108
[post-permissions]: https://github.com/romanpaltsev/social-network/blob/0a9a294ae49bb1a4f70353331857d45d8b7e90a5/posts/views.py#L66-L94
