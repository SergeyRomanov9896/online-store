# Skystore (online-store)

Учебный интернет-магазин на Django. Проект содержит каталог товаров с категориями, админ-панель, фикстуры и команду для загрузки тестовых данных.

## Технологии

- Python 3.14
- Django
- PostgreSQL 16 (драйвер `psycopg2`)
- Poetry
- Pillow (работа с изображениями)
- python-dotenv (настройки из `.env`)

## Установка и запуск

1. Клонируйте репозиторий и перейдите в папку проекта:

```bash
git clone https://github.com/SergeyRomanov9896/online-store.git
cd online-store
```

2. Установите зависимости:

```bash
poetry install
```

3. Создайте базу данных в PostgreSQL:

```bash
sudo -u postgres psql -c "CREATE DATABASE skystore;"
```

4. Создайте файл `.env` на основе примера и укажите свои значения:

```bash
cp .env.example .env
```

5. Примените миграции:

```bash
poetry run python manage.py migrate
```

6. Создайте суперпользователя:

```bash
poetry run python manage.py createsuperuser
```

7. Запустите сервер разработки:

```bash
poetry run python manage.py runserver
```

Сайт будет доступен по адресу http://127.0.0.1:8000/, админ-панель: http://127.0.0.1:8000/admin/.

## Настройки окружения

Параметры подключения к базе хранятся в файле `.env`, который не попадает в репозиторий. Шаблон лежит в `.env.example`. Укажите в нём имя базы, пользователя, пароль, хост и порт PostgreSQL.

## Модели

**Category** (категория):

- `name` — наименование;
- `description` — описание.

**Product** (продукт):

- `name` — наименование;
- `description` — описание;
- `image` — изображение;
- `category` — категория (внешний ключ на `Category`);
- `price` — цена;
- `created_at` — дата создания;
- `updated_at` — дата последнего изменения.

Изображения продуктов сохраняются в папку `media/`.

## Админ-панель

Модели `Category` и `Product` зарегистрированы в админке:

- для категорий отображаются `id` и `name`;
- для продуктов отображаются `id`, `name`, `price` и `category`, доступны фильтр по категории и поиск по названию и описанию.

## Фикстуры и загрузка данных

Тестовые данные лежат в `catalog/fixtures/catalog_data.json`.

Загрузить фикстуру напрямую:

```bash
poetry run python manage.py loaddata catalog/fixtures/catalog_data.json
```

Выгрузить данные в фикстуру:

```bash
poetry run python manage.py dumpdata catalog --indent 4 --output catalog/fixtures/catalog_data.json
```

### Команда load_data

Кастомная команда удаляет все продукты и категории, затем загружает данные из фикстуры:

```bash
poetry run python manage.py load_data
```

## Работа с ORM в shell

Скриншоты запросов лежат в папке `screenshots/`:

1. `01_create_categories` — создание категорий;
2. `02_create_products` — создание продуктов;
3. `03_get_all_categories_and_product` — получение всех категорий и продуктов;
4. `04_get_products_by_category` — фильтрация продуктов по категории;
5. `05_update_product_price` — обновление цены продукта;
6. `06_delete_product` — удаление продукта.

Запуск shell:

```bash
poetry run python manage.py shell
```

## Структура проекта

```
online-store/
├── catalog/
│   ├── fixtures/
│   │   └── catalog_data.json
│   ├── management/
│   │   └── commands/
│   │       └── load_data.py
│   ├── migrations/
│   ├── admin.py
│   ├── models.py
│   └── ...
├── screenshots/
├── manage.py
├── pyproject.toml
├── .env.example
└── README.md
```
