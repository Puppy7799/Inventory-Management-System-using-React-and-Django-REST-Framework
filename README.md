# StockPilot

A full-stack inventory management starter built with React, Vite, Django REST Framework, and SQLite. It includes JWT authentication, role-aware product management, inventory search and filters, low-stock indicators, and a dashboard.

## Requirements

- Python 3.10+
- Node.js 20+
- npm

## Run locally

Open two terminals in the project root.

### 1. Start the Django API

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py seed_demo
.\.venv\Scripts\python.exe manage.py runserver
```

The API is available at `http://127.0.0.1:8000/api/`. Demo accounts:

| Role | Username | Password |
| --- | --- | --- |
| Admin (can add, edit, and delete products) | `admin` | `admin12345` |
| Staff (read-only inventory access) | `staff` | `staff12345` |

### 2. Start the React app

```powershell
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite (normally `http://localhost:5173`) and sign in with either demo account.

## API overview

- `POST /api/auth/token/` and `POST /api/auth/token/refresh/` — obtain and refresh JWTs.
- `GET /api/auth/me/` — current account and role.
- `GET /api/products/` — searchable, filterable, paginated inventory.
- `POST /api/products/`, `PUT/PATCH /api/products/{id}/`, `DELETE /api/products/{id}/` — admin-only product changes.
- `GET /api/dashboard/` — inventory totals, low-stock count, and category breakdown.

Product listing accepts `search`, `category`, and `status` (`in_stock`, `low_stock`, or `out_of_stock`) query parameters. The API uses SQLite by default. For deployment, configure `DJANGO_SECRET_KEY`, `DJANGO_DEBUG=False`, `DJANGO_ALLOWED_HOSTS`, and `DJANGO_CORS_ALLOWED_ORIGINS`; serve it behind HTTPS. The production settings redirect HTTP to HTTPS and enable secure cookies and HSTS.

## GitHub

To publish this project, create an empty GitHub repository, then run these commands from the project root:

```powershell
git init
git add .
git commit -m "Build StockPilot inventory management app"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repository>.git
git push -u origin main
```

Do not commit real credentials or production secrets. The included demo credentials are for local development only.
