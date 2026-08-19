# Django Student Management System (Assignments 1, 2, & 3)

## Features Included:
- **Assignment 1**: Display student list showing Name, Favorite Subject, and Birth Date.
- **Assignment 2**: Form page to create and insert new student records.
- **Assignment 3**:
  - Detailed view page for individual students.
  - Edit page to update student information.
  - Delete action button with confirmation page on the student list.

## Setup Instructions:
1. Extract the project ZIP.
2. Open in Cursor / VS Code.
3. Create virtual environment & install Django:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install django
   ```
4. Run migrations:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```
5. Run server:
   ```bash
   python manage.py runserver
   ```
6. Push to Azure DevOps / GitHub repository as required.
