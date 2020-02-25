## Initial Setup
PRYDE Connect is built on Django, ReactJS, and PostgreSQL. Install PostgreSQL if it is not already and create a database for use in your development environment. PRYDE Connect also uses reCAPTCHA v2 checkbox, you will need to get a secret key from Google's reCAPTCHA website.

Run `pipenv install -r requirements.txt` in the `backend` folder and `npm install` in the `frontend` folder to install the required dependencies for the backend API and ReactJS frontend.

Create a `.env` file in the `backend` folder with the following template:
```
RECAPTCHA_SECRET_KEY = "your_key_here"
DJANGO_SECRET_KEY = "your_key_here"
DATABASE_NAME = "your_db_name_here"
DATABASE_USER = "your_db_user_here"
DATABASE_PASSWORD = "your_db_password_here"
DATABASE_HOST = "your_db_host_here"
DATABASE_PORT = "your_db_port_here"
```

In the `backend` folder, run `pipenv shell` to enter the virtual environment created by `pipenv`. Then run `python manage.py makemigrations api` followed by `python manage.py migrate`. You should then create a superuser to access the admin dashboard for the backend API with `python manage.py createsuperuser` and follow the text prompts to create a superuser.

There are simple scripts in the `backend/scripts` folder that will populate your PostgreSQL database with test users, projects, and collaborators with each script named accordingly.

## Authentication
Users are authenticated and identified through a token based system. Requests to the backend API that require authentication must have the user's authentication token attached to the request. The authentication token is stored in `localStorage`, under the key `pryde_key`. This authentication is passed to the backend API through `request.user.pk`, the `id` of the user that is logged in and making the request.