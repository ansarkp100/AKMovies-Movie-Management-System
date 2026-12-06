# AKMovies – Movie Management System

AKMovies is a Django-based web application designed to manage and organize movie-related information. It provides a structured platform for handling movie records, user accounts, media files, and static resources.

## Project Overview

The project is developed using Django and Python, following a modular architecture that separates movie management, user functionality, and core application logic.

## Features

- Movie management
- Movie information organization
- User management
- Media file handling
- Static file management
- Django-based backend
- SQLite database integration
- Modular application structure

## Technology Stack

- **Backend:** Python, Django
- **Frontend:** HTML, CSS, JavaScript
- **Database:** SQLite3
- **Tools:** VS Code, Git, GitHub

## Project Structure

```text
AKMovies/
│
├── akmovies/       # Main Django application
├── media/          # Uploaded media files
├── movies/         # Movie management application
├── static/         # Static assets
├── user/           # User management application
│
├── db.sqlite3      # SQLite database
└── manage.py       # Django management script
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ansarkp100/AKMovies.git
```

### 2. Navigate to the Project

```bash
cd AKMovies
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install Django

```bash
pip install django
```

Install any additional dependencies required by the project.

### 6. Apply Migrations

```bash
python manage.py migrate
```

### 7. Start the Development Server

```bash
python manage.py runserver
```

Open your browser:

```text
http://127.0.0.1:8000/
```

## Database

The project uses SQLite3 for storing application data and Django ORM for database operations.

## Author

**K ANSAR**

- GitHub: https://github.com/ansarkp100
- Portfolio: https://ansarkp10.github.io/
- Projects Portfolio: https://akprojecthub.github.io/

---

**AKMovies – Django Movie Management Project**
