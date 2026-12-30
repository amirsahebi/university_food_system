# JavanFoods Backend (`university_food_system`)

Backend API and asynchronous workflow engine for **JavanFoods** (`javan-foods.ir`) — a multi-role university food reservation, QR-verified distribution, and operations analytics platform built with **Django 5.1**, **Django REST Framework**, **Celery**, and **PostgreSQL**.

---

## Key Features

- **Multi-Role Architecture:** Supports **Students**, **Meal Receivers**, and **Administrators** with JWT-based authentication (`djangorestframework-simplejwt`) and role-based permissions.
- **Menu & Reservation Engine:** Modular meal scheduling, daily menus, order lifecycle management, and payment tracking (`food`, `menu`, `orders`, `payments`).
- **Asynchronous Workflows:** Background task processing and scheduled jobs powered by **Celery**, **Celery Beat**, and **Redis**.
- **Search & Analytics:** Operational reporting (`reports`) backed by PostgreSQL and **Elasticsearch**.
- **SMS Notifications:** Integrated with **Kavenegar** SMS service for user notifications and alerts.
- **API Documentation:** Interactive Swagger / OpenAPI docs via `drf-yasg`.
- **Observability & Production Readiness:** Configured for **Gunicorn**, **Docker Compose**, **Prometheus** metrics (`django-prometheus`), structured JSON logging, **Graylog**, and **Sentry** integration.

---

## Project Structure

```text
university_food_system/
├── core/                  # Shared utilities, base settings, and core logic
├── users/                 # Authentication, roles, and user profile management
├── food/                  # Meal definitions and catalog management
├── menu/                  # Daily/weekly meal schedules and availability
├── orders/                # Student reservations and meal distribution tracking
├── payments/              # Payment processing and transaction records
├── reports/               # Admin analytics and operational reporting
├── utils/                 # Helper modules and integrations
├── scripts/               # Utility and maintenance scripts
├── deploy/                # Deployment configurations
├── Dockerfile             # Production container image
├── docker-compose.yml     # Multi-service orchestration
├── entrypoint.sh          # Container startup entrypoint
├── gunicorn_config.py     # Gunicorn server configuration
└── requirements.txt       # Python dependencies
```

---

## Tech Stack

- **Framework:** Python · Django 5.1 · Django REST Framework
- **Auth & Security:** SimpleJWT · `django-cors-headers` · `django-ratelimit`
- **Database & Cache:** PostgreSQL · Redis (`django-redis`)
- **Task Queue:** Celery 5.4 · `django-celery-beat`
- **Search:** Elasticsearch 8
- **Monitoring:** Prometheus · Graylog · structured JSON logging
- **Testing:** `pytest` · `pytest-django`
- **Deployment:** Docker · Docker Compose · Gunicorn

---

## Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/amirsahebi/university_food_system.git
cd university_food_system

# 2. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment variables
cp .env.example .env

# 5. Apply migrations and run the development server
python manage.py migrate
python manage.py runserver 8000
```

### Running with Docker Compose

```bash
docker compose up --build
```

### Running Tests

```bash
pytest
```

---

## Related Repository

- **Frontend (Next.js 15 + React 19):** [`university_food_system_frontend`](https://github.com/amirsahebi/university_food_system_frontend)
- **Live Site:** [javan-foods.ir](https://javan-foods.ir)
