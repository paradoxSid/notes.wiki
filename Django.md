### Install Django
* Install Django `pip3 install django`
* Install Django Rest Framework `pip3 install djangorestframework`
### Create Django project
From the command line, `cd` into a directory where you’d like to store your code, then run the following command:
* `django-admin startproject <my_site_name>`
### Django create app
To create your app, make sure you’re in the same directory as `manage.py` and type this command:
* `python manage.py startapp <my_app_name>`
### Migrations
* Create Django migrations `python3 manage.py makemigrations`
* Run Django migrations `python3 manage.py migrate`
### Run Django Server
* Start Django server locally `python3 manage.py runserver`