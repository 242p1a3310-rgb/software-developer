# Django Personal Portfolio

A database-backed personal portfolio. Public visitors can view pages and submit contact messages. Only an authenticated administrator can create, edit, or delete portfolio content through Django Admin.

## Requirements
- Python 3.10 or newer
- Windows, macOS, or Linux

## Setup on Windows
Open Command Prompt in this folder and run:

```bat
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open:
- Public website: http://127.0.0.1:8000/
- Admin panel: http://127.0.0.1:8000/admin/

Sign in to the admin panel with the superuser username and password you created.

## First-time content setup
1. In Admin, open **Portfolio profile** and add your name, headline, introduction, about text, email, location, and social links.
2. Add **Skills**.
3. Add **Projects** and optionally mark some as featured.
4. Add **Education**.
5. Contact form submissions appear under **Contact messages**.

If the Portfolio profile table is empty, the public site uses friendly placeholder text until you add your details.

## Admin-only editing
There are no public create/edit/delete pages for profile, skills, projects, or education. The Django Admin is the content management area. Contact visitors can submit a message; only admins can view and manage submitted messages.

## Important before publishing online
- Set `DEBUG = False`.
- Replace `SECRET_KEY` with a private environment-based secret.
- Configure `ALLOWED_HOSTS` for your domain.
- Use HTTPS and a production-ready hosting/database setup.
- Do not use Django's development server for production.
- Back up the SQLite database regularly.
