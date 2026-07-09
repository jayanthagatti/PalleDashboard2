# Palle Dashboard

A Django-based CRM/dashboard application for managing sales staff and student/lead records.

## Features

- **User Authentication** — custom login, registration, and logout
- **Role-Based Access Control** — two roles: `admin` and `sales`
  - Admins can view all employees and all student records
  - Sales staff can only view and manage students they personally added
- **Employee Management** — view a list of all staff members
- **Student/Lead Management (CRUD)**
  - Add new student records (name, email, age, place, gender, skillset, state)
  - List students (filtered by role)
  - Update student details
  - Delete student records

## Tech Stack

- **Backend:** Python, Django 5.2
- **Database:** MySQL (configurable via environment variables)
- **Frontend:** Django Templates, HTML/CSS
- **Static Files:** WhiteNoise
- **Deployment:** Gunicorn-ready, configured for Render

## Project Structure

```
PalleDashboard/
├── accounts/              # Main app: models, views, urls
│   ├── models.py          # CustomUser and Student models
│   ├── views.py           # Auth and CRUD views
│   ├── urls.py
│   └── migrations/
├── PalleDashboard/         # Project settings and root urls
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── static/css/             # Stylesheets
├── templates/               # HTML templates
├── manage.py
├── requirements.txt
├── build.sh
└── .gitignore
```

## Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/jayanthagatti/Palle-Dashboard.git
cd Palle-Dashboard
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv
```
- Windows: `venv\Scripts\activate`
- Mac/Linux: `source venv/bin/activate`

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure environment variables
Create a `.env` file or set these in your environment:
```
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
DATABASE_URL=mysql://root:yourpassword@localhost:3306/palleskillgun
```

### 5. Run migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Create a superuser (optional, for admin access)
```bash
python manage.py createsuperuser
```

### 7. Run the development server
```bash
python manage.py runserver
```
Visit `http://127.0.0.1:8000/` in your browser.

## User Roles

| Role | Permissions |
|---|---|
| `admin` | View/manage all employees and all students |
| `sales` | View/manage only students they personally added |

## Deployment

This project is configured for deployment on [Render](https://render.com):
- Build command: `./build.sh`
- Start command: `gunicorn PalleDashboard.wsgi`
- Requires a `DATABASE_URL` environment variable pointing to a PostgreSQL or MySQL database

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
