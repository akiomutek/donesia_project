# DONESIA - Django MVP (scaffold)

This is a scaffold of the DONESIA Django project (MVP) created for you.
Includes: user signup/login, profiles, posting feed, and a simple inbox model.

How to use locally:

1. Create and activate a virtual environment
   - `python3 -m venv venv`
   - Linux/macOS: `source venv/bin/activate`
   - Windows PowerShell: `.\venv\Scripts\Activate.ps1`

2. Install dependencies
   - `pip install -r requirements.txt`

3. Run migrations and create a superuser
   - `python manage.py migrate`
   - `python manage.py createsuperuser`

4. Run server
   - `python manage.py runserver`

Open http://127.0.0.1:8000

Notes:
- Set `SECRET_KEY` as an environment variable for production.
- For production deployment use Render, Railway, or other hosts.
