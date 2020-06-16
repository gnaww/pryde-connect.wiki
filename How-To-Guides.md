## Initial Setup
PRYDE Connect is built on Django, ReactJS, and PostgreSQL. Install PostgreSQL if it is not already installed and create a database for use in your development environment. PRYDE Connect also uses reCAPTCHA v2 checkbox, you will need to get a secret key from Google's reCAPTCHA website.

Run `pipenv install -r requirements.txt` in the `backend` folder and `npm install` in the `frontend` folder to install the required dependencies for the backend API and ReactJS frontend. If you don't have the `pipenv` package, run `pip install pipenv`.

Create a `.env` file in the `backend` folder with the following template:
```
RECAPTCHA_SECRET_DEV_KEY = ''
DJANGO_SECRET_KEY = ''
DATABASE_NAME = ''
DATABASE_USER = ''
DATABASE_PASSWORD = ''
DATABASE_HOST = ''
DATABASE_PORT = 0
EMAIL_HOST = ''
EMAIL_HOST_USER = ''
EMAIL_HOST_PASSWORD = ''
```
The variable names should be pretty self explanatory, just fill them in with the appropriate information that matches your setup.

In the `backend` folder, run `pipenv shell` to enter the virtual environment created by `pipenv`. Then run `python manage.py makemigrations api` followed by `python manage.py migrate`. You should then create a superuser to access the admin dashboard for the backend API with `python manage.py createsuperuser` and follow the text prompts to create a superuser account.

There are simple Python scripts in the `backend/scripts` folder that will populate your PostgreSQL database with test users, projects, and collaborators with each script named accordingly.

## Deploying to Production Server
The current method can and should be improved, I just never found time to automate the process. To deploy local/development changes to the live production server, I have been using the File Manager on the [server dashboard (cPanel)](https://cu-humec-03.mediathree.net:2083/). In terms of repo organization, the `master` branch contains the code that should be running on the live server. The `develop` branch and any other branches are not ready for deployment to prod yet. In the future, the below steps should probably be automated with a shell script that uses `scp` to upload the files to the server or something similar.

Follow the steps below in the File Manager of cPanel:

For the backend server, navigate to the the folder in `/home/pcdev/backend/` containing the file you want to update and click the Upload button at the top menu bar. Drag and drop the file from your computer into the upload screen and overwrite the file you want to update. You can overwrite multiple files in the same folder at once, but you cannot do it at the same time for files in different folders. You can also only upload files and not whole folders, so you will need to manually create folders in the server's filesystem and then upload the files to the folder following the same steps as before. Once you have uploaded and overwritten all the files on the server to match the updated ones on your local machine, go back to the main menu of cPanel and click Setup Python App. Once there, restart the corresponding application (should be `prydeconnect.bctr.cornell.edu/api`). Your changes to the backend server should now be deployed!

For the frontend, you will first need to build the changes you've made using `npm run build` in the `frontend` folder. This should be done locally on your computer. This will create a `build` folder in the `frontend` folder of your local repo. You will then need to follow the same steps to upload and overwrite files as when updating the backend server, except this time in `/home/pcdev/public_html/`. You will need to upload and overwrite the files in the root of `/home/pcdev/public_html/` and the files in the subfolders of `/home/pcdev/public_html/static/`. You should delete any old files that exist in `/home/pcdev/public_html/` from previous production build versions of the frontend, I usually just look at the last modified timestamp to know which files to delete. Once you have uploaded and overwritten all the build files, the changes to the frontend server will be deployed without any further steps.

## Adding new options to create profile/project questions
For adding new options to the research topics and research interests, refer to this commit: https://github.com/gnaww/pryde-connect/commit/dd033885778172f19548564e8ba4ba476d26332f

For adding new options to the age ranges and delivery modes, refer to this commit: https://github.com/gnaww/pryde-connect/commit/54a4c4762777bd64368e832b8a8d65706aa7b06b

## Adding a new admin user to access the Admin Dashboard
**Important**

If when you go to [cPanel](https://cu-humec-03.mediathree.net:2083/), you see a message like "This site can't be reached" or something similar that means your IP address was not added to the whitelisted IP addresses for cPanel. To whitelist your IP address follow these steps:
1. Log onto https://cornell.media3.net/ with your Cornell information.
2. Click on **My Services** in the sidebar on the left (by default it should bring you to **My Services** though).
3. Click on the red link `cu-humec-03` under **SERVERNAME**.
4. This should bring you to a page labelled **Instances/Sites**.  Click on **Security Suite** in the sidebar on the left.
5. This should bring you to a page labelled **Security Suite**. Click on the tab **Allow List** on this page.
6. Submit your IP address in the box labelled "New Ip To allow:". It should display your current IP address in a yellow box underneath, but if you cannot find it you can also get your IP address from this website: https://mxtoolbox.com/whatismyip/
7. Now you should be able to go to [cPanel](https://cu-humec-03.mediathree.net:2083/) and load the login page.

**To add a new admin account to access the admin dashboard:**
1. Log onto the [cPanel](https://cu-humec-03.mediathree.net:2083/)
2. Under the **Software** section click on **Setup Python App** and click on the pencil icon to edit the **prydeconnect.bctr.cornell.edu/api** application.
3. Copy the command at the top of the page to enter the Python virtual environment (you can click on the text to copy it to your clipboard). It currently is `source /home/pcprod/virtualenv/backend/3.7/bin/activate && cd /home/pcprod/backend`, but this may be inaccurate in the future.
4. Go back to the main menu of cPanel and under the **Advanced** section, click on **Terminal**.
5. In **Terminal**, right click on the terminal window and paste the command you copied from step 3 into the terminal and hit Enter.
6. Type in `python manage.py createsuperuser` and hit Enter. This is the Django command to create an admin user.
7. Follow the text prompts and enter the email and password to use as the new admin account credentials. Press Enter to submit your email/password/pass confirmation. Your email cannot already be used by another user or admin account on the website. **Note**: Nothing will appear on the terminal when you are typing in the password, just press Enter when you are done typing your password/password confirmation.
8. You can now log into the admin dashboard at [prydeconnect.bctr.cornell.edu/api/admin](https://prydeconnect.bctr.cornell.edu/api/admin) and make whatever changes you want.

Your terminal window should look like this if you completed all these steps successfully:
![Screenshot of terminal window after successfully adding a new admin user](https://i.imgur.com/xYArO3q.png)