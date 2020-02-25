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

## Deploying to Production Server
The current method can and should be improved, I just never found time to automate the process. To deploy local/development changes to the live production server, I have been using the File Manager on the [server dashboard](https://cu-humec-03.mediathree.net:2083/). In terms of repo organization, the `master` branch contains the code that should be running on the live server. The `develop` branch and any other branches are not ready for deployment yet.

For the backend server, navigate to the the folder in `/home/pcdev/backend/` containing the file you want to update and click the Upload button at the top menu bar. Drag and drop the file from your computer into the upload screen and overwrite the file you want to update. You can overwrite multiple files in the same folder at once, but you cannot do it at the same time for files in different folders. You can also only upload files and not whole folders, so you will need to manually create folders in the server's filesystem and then upload the files to the folder following the same steps as before. Once you have uploaded and overwritten all the files on the server to match the updated ones on your local machine, go back to the main menu of the server dashboard and click Setup Python App. Once there, restart the corresponding application. Your changes to the backend server should now be deployed!

For the frontend, you will first need to build the changes you've made using `npm run build` in the `frontend` folder. This will create a `build` folder in the `frontend` folder of the project. You will then need to follow the same steps to upload and overwrite files as when updating the backend server, except this time in `/home/pcdev/public_html/`. You will need to upload and overwrite the files in the root of `/home/pcdev/public_html/` and the files in the subfolders of `/home/pcdev/public_html/static/`. You should delete any old files that exist in `/home/pcdev/public_html/` from previous production build versions of the frontend. Once you have uploaded and overwritten all the build files, the changes to the frontend server will be deployed without any further steps.


## Authentication
Users are authenticated and identified through a token based system. Requests to the backend API that require authentication must have the user's authentication token attached to the request. The authentication token is stored in `localStorage`, under the key `pryde_key`. This authentication is passed to the backend API through `request.user.pk`, the `id` of the user that is logged in and making the request.

## Adding new options to create profile/project questions
For adding new options to the research topics and research interests, refer to this commit: https://github.com/gnaww/pryde-connect/commit/dd033885778172f19548564e8ba4ba476d26332f

For adding new options to the age ranges and delivery modes, refer to this commit: https://github.com/gnaww/pryde-connect/commit/54a4c4762777bd64368e832b8a8d65706aa7b06b