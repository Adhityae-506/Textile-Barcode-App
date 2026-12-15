# Textile Barcode App

A textile inventory and dispatch application built to make day-to-day fabric operations easier to manage. It keeps track of fabric types, individual fabric rolls, barcode labels, available stock, and outgoing dispatches in one place.

The idea is to connect the work on the production side with the work involved in preparing and recording a dispatch. Rolls get a unique number and barcode, stock is updated as rolls are added or dispatched, and dispatch details can be reviewed and printed.

## What the app covers

- **Fabric management** – create fabric types and view their available stock.
- **Barcode generation** – create a barcode for each roll using its fabric, meter quantity, weight, and machine/loom number.
- **Roll tracking** – view roll details and identify rolls that are still available for dispatch.
- **Stock overview** – check fabric-wise stock and view stock distribution in a chart.
- **Dispatch workflow** – enter customer and vehicle details, scan roll barcodes, review the selected rolls, and confirm the dispatch.
- **Dispatch records** – browse dispatches, filter them by date, and view the details of a completed dispatch.
- **Printable dispatch documents** – prepare a dispatch document with roll-wise and overall totals.
- **Dashboard charts** – view recent dispatch information, stock distribution, and monthly dispatch/production summaries.
- **Login and protected pages** – authenticate users before accessing the main application.

## Tech stack

| Area | Technology |
| --- | --- |
| Frontend | React, Vite, React Router |
| Styling and UI | Tailwind CSS, shadcn/ui, Radix UI, Lucide |
| Charts | Recharts |
| Backend | Python, Django, Django REST Framework |
| Authentication | Simple JWT |
| Database | PostgreSQL |
| Barcode generation | python-barcode (Code 128), JsBarcode |
| Printing and documents | react-to-print, jsPDF, ReportLab |
| Other | Axios, React Query, Pillow, WhiteNoise, Gunicorn |

## Project structure

```text
Textile-Barcode-App/
├── backend/
│   ├── barcode_management/       # Django project configuration
│   ├── inventory/                # Fabric, roll, barcode and dispatch logic
│   │   ├── migrations/           # Database migrations
│   │   ├── models.py             # Database models
│   │   ├── serializer.py         # REST API serializers
│   │   ├── urls.py               # API routes
│   │   ├── utils.py              # Dispatch numbering and cache helpers
│   │   └── views.py              # API views and business logic
│   ├── manage.py
│   ├── requirements.txt
│   └── Procfile
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── auth/
│   │   │   ├── barcode/
│   │   │   ├── dashboard/
│   │   │   ├── dispatch/
│   │   │   ├── fabric/
│   │   │   ├── layout/
│   │   │   ├── stocks/
│   │   │   └── ui/
│   │   ├── pages/
│   │   └── services/              # API client and route configuration
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## Run it locally

You'll need **Python**, **Node.js**, **npm**, and access to a **PostgreSQL database**.

### 1. Clone the repository

```bash
git clone https://github.com/Adhityae-506/Textile-Barcode-App.git
cd Textile-Barcode-App
```

### 2. Set up the backend

Move into the backend directory and create a virtual environment:

```bash
cd backend
python -m venv venv
```

Activate it:

**Windows (PowerShell)**

```powershell
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source venv/bin/activate
```

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file inside the `backend/` directory:

```env
SECRET_KEY=your_django_secret_key
DATABASE_URL=postgresql://username:password@host:5432/database_name
```

Use a PostgreSQL connection string for your database. Keep the secret key and database credentials private; do not commit the `.env` file.

Before starting locally, note that the committed Django settings are configured for the deployed frontend/backend domains. For local development, adjust `backend/barcode_management/settings.py` (or use a separate development settings module) to allow the local frontend and backend:

```python
DEBUG = True
ALLOWED_HOSTS = ["127.0.0.1", "localhost"]
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",
    "http://127.0.0.1:5173",
]
```

Use these development values only for local work. Keep `DEBUG = False` and configure the actual deployed domains in production.

### 4. Apply database migrations

From the `backend/` directory:

```bash
python manage.py migrate
```

Create an admin account if you need to access the Django admin:

```bash
python manage.py createsuperuser
```

### 5. Start the backend

```bash
python manage.py runserver
```

The Django development server starts at [http://127.0.0.1:8000](http://127.0.0.1:8000).

### 6. Set up the frontend

Open a second terminal and move to the frontend directory:

```bash
cd frontend
npm install
```

Create a `.env` file inside `frontend/` and point it to the backend:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Start the Vite development server:

```bash
npm run dev
```

Vite will show the local frontend URL in the terminal (normally [http://localhost:5173](http://localhost:5173)).

## API overview

The backend API is mounted under `/api/`. The main routes include:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/login/` | Obtain JWT access and refresh tokens |
| POST | `/api/token/refresh/` | Refresh an access token |
| POST | `/api/logout/` | Blacklist a refresh token |
| GET | `/api/auth/check/` | Check the authenticated user's session |
| GET / POST | `/api/fabrics/` | List and create fabric types |
| GET | `/api/fabrics/stock_distribution/` | Get stock distribution for the dashboard |
| GET | `/api/fabrics/{id}/rolls/` | View available rolls for a fabric |
| GET / POST | `/api/barcode/` | List or create roll/barcode records |
| GET | `/api/barcode/list_barcode/` | List rolls that are still available |
| GET | `/api/barcode/{id}/preview/` | Generate a barcode image |
| GET / POST | `/api/dispatch/` | List or create dispatch records |
| GET | `/api/dispatch/recent_dispatch/` | Get recent dispatches |
| GET | `/api/dispatch/by_date/` | Filter dispatches by date |
| POST | `/api/dispatch/add_roll/` | Validate a barcode before adding a roll |
| POST | `/api/dispatch/preview/` | Preview the selected dispatch |
| POST | `/api/dispatch/confirm_dispatch/` | Confirm a dispatch |
| GET | `/api/dispatch/{id}/dc/` | Get dispatch document details |
| GET | `/api/dashboard/` | Get dashboard chart data |

Most application API routes require a valid JWT access token. The frontend attaches the token as a Bearer token and attempts to refresh it when an API request returns an authentication error.

## Deployment notes

The repository includes a backend `Procfile` for Gunicorn and a `frontend/vercel.json` file for frontend routing. The current Django settings contain a production host and CORS origin, while the frontend API URL is environment-based.

Before deploying your own instance, update the following for your environment:

- Set `SECRET_KEY` and `DATABASE_URL` in the backend hosting provider.
- Set `VITE_API_URL` in the frontend hosting provider to the deployed backend URL (without the trailing `/api`, because the frontend adds that path).
- Add your frontend domain to Django's `CORS_ALLOWED_ORIGINS`.
- Add the backend domain to Django's `ALLOWED_HOSTS`.
- Review database backups, static files, token storage, and production security settings.

## Notes

This project is designed around a textile workflow: fabric is recorded first, rolls are created against a fabric type, and dispatches are built by scanning the barcodes attached to those rolls. Stock figures are updated as rolls are added and dispatched.

The README describes the current source structure and API implementation. It does not imply that automated tests or a fresh deployment have been run as part of this documentation update.

## Feedback

Suggestions, bug reports, and improvements are welcome. Feel free to open an issue in the repository.
