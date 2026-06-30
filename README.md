# EstudioJuridico — Law Firm Management System

Internal web application built with **Django** to digitize the day-to-day operations of a law firm. Developed during my software development internship (2024) to replace manual, paper- and spreadsheet-based workflows with a single web platform.

## What it does

- **Clients** — registry and management of the firm's clients
- **Cases (Expedientes)** — tracking and management of legal files
- **Appointments (Turnos)** — scheduling and follow-up
- **Reports (Informes)** — internal reporting
- **Users & roles** — authentication and authorization with role-based permissions (`usuarios`, `profesionales`)

## Tech stack

- **Backend:** Python, Django
- **Database:** PostgreSQL (production) / SQLite (local development)
- **Frontend:** Django templates, HTML, CSS, JavaScript

## Project structure

The project is organized as Django apps by domain:

```
clientes/        # client management
expedientes/     # legal case tracking
turnos/          # appointment scheduling
informes/        # internal reports
usuarios/        # authentication & user accounts
profesionales/   # staff / roles
core/            # shared configuration
```

## Running locally

```bash
git clone https://github.com/joseviudes/EstudioJuridico.git
cd EstudioJuridico

python -m venv env
source env/bin/activate          # Windows: env\Scripts\activate

pip install -r requirements.txt

cp .env.example .env             # set your own SECRET_KEY and DB settings
python manage.py migrate
python manage.py runserver
```

The app will be available at `http://127.0.0.1:8000/`.

## Environment variables

This project reads configuration from a `.env` file (never commit it). Use `.env.example` as a template:

```
SECRET_KEY=your-secret-key-here
DEBUG=True
DATABASE_URL=postgres://user:password@localhost:5432/estudio
```

## Note

Developed in an internship context. This public version runs on **demo data only** — it contains no real client information.
