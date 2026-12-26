# Smart Inventory and Order Management System

A Django web application for managing products, categories, customers, stock movements, orders and reports.

## Features

- Dashboard with product, customer, order, sales and low-stock summaries.
- Product management with SKU, category, price, quantity and reorder level.
- Category and customer management.
- Stock-in and stock-out movements with insufficient-stock checks.
- Order creation that records order items and deducts stock.
- Sales and inventory reports.
- Sign-in, staff registration and Django admin.

## Technology

- Python 3.10 or newer
- Django 5.2
- SQLite for local development; PostgreSQL through `DATABASE_URL`
- WhiteNoise for static files and Gunicorn for deployment

## Run locally

From the repository root:

```bash
python -m venv .venv
```

Activate the environment and install the dependencies:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

On macOS or Linux, activate with `source .venv/bin/activate`; copy `.env.example` to `.env`.

Before running, replace the sample `DJANGO_SECRET_KEY` in `.env` with a newly generated value:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Then run:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/ and sign in. No default admin password is included.

## Main pages

| Page | URL |
| --- | --- |
| Dashboard | `/` |
| Products | `/products/` |
| Categories | `/categories/` |
| Customers | `/customers/` |
| Stock movements | `/inventory/` |
| Orders | `/orders/` |
| Reports | `/reports/` |
| Django admin | `/admin/` |

## Configuration

The application loads a local `.env` file. Set:

- `DJANGO_SECRET_KEY` to a private, randomly generated key.
- `DJANGO_DEBUG=true` for local development; use `false` for a public deployment.
- `DJANGO_ALLOWED_HOSTS` to a comma-separated list of hostnames, such as `localhost,127.0.0.1`.
- `DATABASE_URL` when using PostgreSQL; without it, Django uses the local SQLite database.

Never commit `.env`, production credentials, or a local database. `.env.example` contains only setup placeholders.

## Deploying

The project includes Gunicorn and WhiteNoise. A typical Render configuration uses:

**Build command**

```bash
pip install -r requirements.txt && python manage.py collectstatic --no-input && python manage.py migrate
```

**Start command**

```bash
gunicorn config.wsgi:application --bind 0.0.0.0:$PORT
```

Set `DJANGO_SECRET_KEY`, `DJANGO_DEBUG=false`, `DJANGO_ALLOWED_HOSTS` and a PostgreSQL `DATABASE_URL` in the hosting service's environment. Create an administrator after deployment with `python manage.py createsuperuser`. The repository does not currently contain a live deployment URL.

## Project layout

- `config/` — Django settings and server entry points.
- `inventory/` — models, forms, views, URL routes and migrations.
- `templates/` — Django templates.
- `static/` — CSS and JavaScript.

This is a Django application; GitHub Pages cannot run its Python backend.
