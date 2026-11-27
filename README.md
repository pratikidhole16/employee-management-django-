# Employee Management System | Django

A Django-based Employee Management System developed to understand real-world Django application development, project structure, and CRUD (Create, Read, Update, Delete) operations.

The application allows users to manage employee records through a simple web interface, while Django Admin provides an additional way to manage employee data.

## Features

- Add new employee records
- View employee details
- Update existing employee information
- Delete employee records
- Manage employee data through Django Admin Panel
- Database operations using Django ORM
- SQLite database integration
- User-friendly interface using HTML and CSS

## Tech Stack

- **Programming Language:** Python
- **Framework:** Django
- **Database:** SQLite
- **Frontend:** HTML, CSS
- **ORM:** Django ORM

## Project Structure

```text
EmployeeManagementSystem/
│
├── manage.py
├── db.sqlite3
│
├── project_name/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── employee/
│   ├── migrations/
│   ├── templates/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   └── apps.py
│
└── README.md
```

*Note: Project and app folder names may differ depending on your implementation.*

## How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd EmployeeManagementSystem
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Mac/Linux:**

```bash
source venv/bin/activate
```

### 4. Install Django

```bash
pip install django
```

### 5. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Create an Admin User (Optional)

```bash
python manage.py createsuperuser
```

Follow the instructions to create your admin credentials.

### 7. Run the Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

To access the Django Admin Panel:

```text
http://127.0.0.1:8000/admin/
```

## Learning Outcomes

Through this project, I gained practical understanding of:

- Django project and app structure
- Models, Views, and URL routing
- CRUD operations in Django
- Django ORM and database handling
- SQLite database integration
- Django Admin Panel configuration
- Database migrations
- Running and testing a Django application locally

## Future Improvements

- User authentication and authorization
- Employee search and filtering
- Employee profile management
- REST API integration

## Author

**Pratik Idhole**

GitHub: https://github.com/pratikidhole16
