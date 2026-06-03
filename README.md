# lms-backend-django-main

A Django REST API backend for a simple Learning Management System (LMS). This project provides user authentication, user profile management, and course creation for Admin and Instructor roles.

## What this project does

This backend currently supports:
- User registration and login
- JWT-based authentication
- Profile viewing, updating, and deletion
- Course creation by `ADMIN` and `INSTRUCTOR`
- MySQL-backed persistence

## Technology stack

- Python 3.x
- Django
- Django REST Framework
- MySQL
- PyJWT

## Project structure

```text
lms-backend-django-main/
├── Learning_Management_System/   # Django project settings and URL routing
├── course/                        # Course models, serializers, and views
├── user_app/                      # User authentication and profile logic
├── manage.py                      # Django management entry point
└── README.md                      # Project documentation
```

## Setup instructions

1. Clone the repository
   ```bash
   git clone https://github.com/Bhavana-Reddy-Seelam/LMS-API.git
   cd LMS_API
   ```

2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
   On macOS/Linux, use:
   ```bash
   source venv/bin/activate
   ```

3. Install dependencies
   ```bash
   pip install django djangorestframework mysqlclient PyJWT
   ```

4. Configure MySQL
   - Create a database named `LMS_DB`
   - Update the credentials in `Learning_Management_System/settings.py` if needed

5. Apply migrations
   ```bash
   python manage.py migrate
   ```

6. Run the backend
   ```bash
   python manage.py runserver
   ```

The API will be available at:
```text
http://127.0.0.1:8000/
```

## API endpoints

### User routes

Base path: `/user/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/user/` | Login user | No |
| POST | `/user/register/` | Register new user | No |
| GET | `/user/profile/` | Fetch logged-in user profile | Yes |
| PUT | `/user/update/` | Update user phone number | Yes |
| DELETE | `/user/delete/` | Delete logged-in user account | Yes |

### Course routes

Base path: `/course/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/course/register/` | Create a course | Yes (Admin or Instructor) |

## Authentication

Use a JWT token in the `Authorization` header:

```http
Authorization: Bearer <your_token>
```

## Notes

- This project uses a custom JWT flow rather than Django session authentication.
- Course creation is restricted to `ADMIN` and `INSTRUCTOR` users.
- It is a solid starting point for extending the LMS with lessons, enrollments, and quizzes.
