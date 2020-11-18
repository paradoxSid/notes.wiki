## Method 1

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

## Method 2

* Setup aws ec2 instance with an Ubuntu machine.
* In Security Groups add `Custom TCP` with `Port range: 8000 and 8080`.
* Connect to aws instance via ssh.
* In Django's `settings.py` set `ALLOWED_HOSTS = ['*']`.
* Run Django with `python3 manage.py runserver 0.0.0.0:8000`.
* You server is running at port `8000`, You can access it using your instance’s Public IPv4.

**To Keep The server running**
* Install screen with `sudo apt-get install screen`.
* Create a new screen with `screen -S <screen_name>`.
* Run the Django application inside screen same as you would have ran it in without screen.
* If you want to back to your main terminal press key shortcut `ctrl+a+d`.
* To continue with a screen `screen -r <screen_name>`.
* To remove a screen `screen -X -S <screen_name> quit`.

This way screen will keep the Django sever online even if you close the ssh client.