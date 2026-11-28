# Django Coffee Site

Сайт-блог на Django с публикациями о кофе, категориями и пользовательскими аккаунтами. Проект запускается через Docker Compose и использует PostgreSQL, Gunicorn и Nginx.

## Возможности

- главная страница со списком публикаций и пагинацией;
- просмотр публикации и публикаций выбранной категории;
- регистрация, вход и выход из аккаунта;
- просмотр профиля автора;
- создание публикаций для вошедших пользователей;
- управление публикациями и категориями в Django Admin.

## Технологии

- Python 3
- Django 4.0.6
- Django REST Framework
- PostgreSQL
- Docker Compose
- Gunicorn и Nginx

Зависимости Python указаны в `project/reqs.txt`.

## Важно перед запуском

Скрипт `project/entrypoint.sh`, который используется обоими Compose-файлами, выполняет команду:

```bash
python manage.py flush --noinput
```

Она очищает все данные в подключённой базе при каждом запуске контейнера приложения. Не запускайте Compose для базы с нужными данными, пока не удалите этот шаг или не замените его безопасной для проекта командой. После очистки выполняются миграции и сбор статических файлов.

Compose-конфигурации используют файлы переменных окружения `.env.dev`, `.env.prod` и `.env.prod.db` в каталоге `project/`. Проверьте и замените значения для своего окружения. Не публикуйте реальные пароли, ключи и другие секреты.

## Запуск через Docker

Нужны установленный Docker Engine и Docker Compose. Выполняйте команды из каталога `project/`:

```bash
cd project
```

### Режим разработки

После проверки предупреждения выше запустите:

```bash
docker compose -f docker-compose.yml up --build
```

Сайт будет доступен на http://localhost:8000/. Этот Compose-файл запускает Django development server и PostgreSQL.

### Конфигурация с Nginx и Gunicorn

В репозитории также есть Compose-конфигурация с Gunicorn и Nginx. После проверки предупреждения и переменных окружения запустить её можно так:

```bash
docker compose -f docker-compose.prod.yml up --build
```

В этой конфигурации Nginx опубликован на порту 1337, поэтому сайт открывается по адресу http://localhost:1337/.

Остановить выбранную конфигурацию можно сочетанием `Ctrl+C`. Чтобы завершить и удалить контейнеры:

```bash
docker compose -f docker-compose.yml down
```

Для второго Compose-файла замените имя файла на `docker-compose.prod.yml`. Команда `down` без флага `-v` сохраняет именованные тома Docker.

## Основные URL

| URL | Назначение |
|---|---|
| `/` | Главная страница с публикациями |
| `/post/{slug}/` | Страница публикации |
| `/category/{slug}/` | Публикации категории |
| `/register/` | Регистрация |
| `/login/` | Вход |
| `/logout/` | Выход |
| `/profile/{username}` | Профиль пользователя |
| `/add-post/` | Форма создания публикации; требуется вход |
| `/admin/` | Панель Django Admin |

## Структура

- `project/blog/` — модели публикаций и категорий, представления и шаблоны;
- `project/project/` — настройки Django и корневые URL;
- `project/docker-compose.yml` — Compose для development server и PostgreSQL;
- `project/docker-compose.prod.yml` — Compose для Gunicorn, Nginx и PostgreSQL;
- `project/nginx/` — конфигурация Nginx;
- `project/reqs.txt` — Python-зависимости.

## Тесты

В приложении есть файл `project/blog/tests.py`, но он содержит пустой каркас. Отдельная настроенная инструкция по запуску тестов в репозитории отсутствует.
