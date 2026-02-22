# OWAY USA Backend API

Мощный бэкенд для системы логистики и складского учета OWAY, построенный на Django REST Framework. Система обеспечивает управление грузами, складами, биллингом и уведомлениями.

---

### 🚀 Стек технологий

*   **Язык:** Python 3.8+
*   **Фреймворк:** Django 4.2.6
*   **API:** Django REST Framework (DRF)
*   **База данных:** PostgreSQL
*   **Очереди задач:** Celery (с использованием Redis/RabbitMQ)
*   **Real-time:** Django Channels (WebSockets)
*   **Документация:** Swagger / ReDoc (drf-yasg)
*   **Контейнеризация:** Docker & Docker Compose
*   **Сервер:** Gunicorn / Daphne

---

### 📂 Структура проекта

*   `apps/` — основные модули приложения (пользователи, грузы, склады, биллинг и др.).
*   `oway_usa_api/` — настройки проекта, маршрутизация и WSGI/ASGI конфигурации.
*   `docker/` — конфигурационные файлы для Docker.
*   `templates/` — HTML-шаблоны (в основном для почтовых рассылок).

---

### 🛠 Установка и запуск

#### 1. Локально (без Docker)

1.  **Клонируйте репозиторий:**
    ```bash
    git clone https://github.com/your-repo/oway-usa-api.git
    cd oway-usa-api
    ```

2.  **Создайте и активируйте виртуальное окружение:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # Для Linux/macOS
    # venv\Scripts\activate  # Для Windows
    ```

3.  **Установите зависимости:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Настройте переменные окружения:**
    Создайте файл `.env` в корне проекта и заполните его по примеру:
    ```env
    SECRET_KEY=your_secret_key
    DEBUG=True
    POSTGRES_DB=oway_db
    POSTGRES_USER=postgres
    POSTGRES_PASSWORD=postgres
    POSTGRES_HOST=localhost
    POSTGRES_PORT=5432
    ```

5.  **Примените миграции:**
    ```bash
    python manage.py migrate
    ```

6.  **Запустите сервер:**
    ```bash
    python manage.py runserver
    ```

#### 2. Через Docker Compose

Убедитесь, что у вас установлены [Docker](https://docs.docker.com/get-docker/) и [Docker Compose](https://docs.docker.com/compose/install/).

```bash
docker-compose up --build
```

---

### 📖 API Документация

После запуска сервера документация доступна по следующим адресам:

*   **Swagger:** `http://localhost:8000/swagger/`
*   **ReDoc:** `http://localhost:8000/redoc/`

---

### 🏗 Основные эндпоинты

*   `/api/users/` — управление пользователями и аутентификация.
*   `/api/cargos/` — работа с грузами.
*   `/api/warehouses/` — управление складами.
*   `/api/billing/` — финансовые операции и счета.
*   `/api/notifications/` — система уведомлений.

---

### 🧪 Разработка

При создании нового приложения (app) не забывайте регистрировать его в `oway_usa_api/urls.py` и `INSTALLED_APPS` (если требуется разделение настроек).

Для работы с Celery используйте команду:
```bash
celery -A oway_usa_api worker -l info
```
