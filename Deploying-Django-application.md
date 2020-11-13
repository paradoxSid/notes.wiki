### Prerequisites
* Python `brew install python3`
* pip
* virtualenv `pip3 install virtualenv` 
* awsebcli `brew install awsebcli`

### Configure Django application
* Go to the application base dir and activate virtualenv
* Create a folder with `mkdir .ebextensions`
* Create a file `./.ebextensions/db-migrate.config` and add the below lines to 
```
container_commands:
  01_migrate:
    command: "django-admin.py migrate"
    leader_only: true
option_settings:
  aws:elasticbeanstalk:application:environment:
    DJANGO_SETTINGS_MODULE: ebdjango.settings
```
* Initialize eb cli with `eb init -p python-3.6 plex-backend`
  * Your `aws-access-id or aws-secret-key` can be found [here](https://console.aws.amazon.com/iam/home#/security_credential).
* Create an environment and deploy your application to it with eb create. 
```
eb create django-env
```
*** This may take upto 5 minutes ***
* Domain name of the new environment can be found with `eb status` under `CNAME`. Copy it.
* Inside `ALLOWED_HOSTS` in your `Django's settings.py` add the above copied domain names.
* Now deploy your Django app with `eb deploy`
* You can open the app with `eb open`
