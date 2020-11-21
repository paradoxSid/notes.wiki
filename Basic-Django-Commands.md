### Install Django
* Install Django `pip3 install django`
* Install Django Rest Framework `pip3 install djangorestframework`
### Create Django project
From the command line, `cd` into a directory where you’d like to store your code, then run the following command:
* `django-admin startproject <my_site_name>`
### Django create app
To create your app, make sure you’re in the same directory as `manage.py` and type this command:
* `python manage.py startapp <my_app_name>`
### Super User
* Create Django super user `python3 manage.py createsuperuser`
### Migrations
* Create Django migrations `python3 manage.py makemigrations`
* Run Django migrations `python3 manage.py migrate`
### Run Django Server
* Start Django server locally `python3 manage.py runserver`
### Useful Makefile
* Copy paste the below code snippet in a file name `Makefile` in the same directory as `manage.py`.
* Run `make help` to see all the useful Django make commands.
* **Remember to save all the python installed packages in a file named `./requirements/dev.txt`**
* To create a file from list of already installed packages `mkdir ./requirements; pip3 freeze > ./requirements/dev.txt`
```Makefile
VIRTUAL_ENV=.venv
PYTHON_PATH=${VIRTUAL_ENV}/bin/
.DEFAULT_GOAL := help

define BROWSER_PYSCRIPT
import webbrowser
webbrowser.open("http://localhost:8000/")
endef
export BROWSER_PYSCRIPT

venv:  ## Create python virtualenv at `./venv/`
	if [ ! -d "./${VIRTUAL_ENV}" ]; \
	then clear; virtualenv ${VIRTUAL_ENV}; \
	else clear; echo "Virtual Environment folder ${VIRTUAL_ENV} already exists"; \
	fi

install: venv  ## Install and setup project dependencies
	${PYTHON_PATH}python3 -m pip install -r requirements/dev.txt
ifneq ($(CI),True)
	${PYTHON_PATH}python3 manage.py migrate
endif

djrun: install  ## Start Django server locally
	clear
	${PYTHON_PATH}python3 -c "$$BROWSER_PYSCRIPT"
	${PYTHON_PATH}python3 manage.py runserver

djmigrate:  ## Run Django migrations
	${PYTHON_PATH}python3 manage.py migrate

djmm:  ## Create Django migrations
	${PYTHON_PATH}python3 manage.py makemigrations

help:  ## Display this help
	# https://marmelab.com/blog/2016/02/29/auto-documented-makefile.html
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-12s\033[0m %s\n", $$1, $$2}'
.PHONY: help
```