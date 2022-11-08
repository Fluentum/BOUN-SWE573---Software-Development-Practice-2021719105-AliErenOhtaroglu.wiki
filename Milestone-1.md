## PART 1 OF TUTORIAL

djangogirls directorysi 573project directory oldu

C:\Users\pj2368\573project>

myvenv -> 573venv olarak degistirildi. virtual environment.

573venv\Scripts\activate v. env is activated

now the command line: (573venv) C:\Users\pj2368\573project>

pip install -r requirements.txt -> I did not use this method to install django. Was already installed.

python -m pip install --upgrade pip -> pipi upgrade ediyor

Django~=3.2.10 -> yerine Django 4.1.3 kuruldu

django-admin komutu calismadi, cmdýi sag tiklayarak run as admin olarak calistirman gerekiyormus.

Your new project has been created! You can check out your new project by navigating inside your project by 
typing: cd project_name and then run the following command: python manage.py runserver.

some information:

outer folder named folder is just a container. you can rename it anything you like
manage.py -> you can use this utility to interact with your project. this is a command line utility.
inner 573project directory is the actual python package for my project. To import anything into my project I need this name. 573project.urls as an example.

__init__.py -> this tells python that this is a python package. 
settings.py -> settings and configurations for my project
urls.py -> this shows the table of contents of site.
asgi.py -> asgi-compatible web servers'entry point to the site
wsgi.py -> wsgi-compatible "        "          "           "


python manage.py runserver -> starts the django development server, 
do this in the same file where your manage.py is located

http://127.0.0.1:8000/ Ip number and port

A project consists of configurations and apps. 

polls -> this name is changed with zenmind. this is an app name.


manage.py startapp polls -> in the same directory with manage.py. This creates the directory structure to start building the app.

views.py -> you are creating the views in this file. 

to view this file, you need to connect it with a url. url is the adress given a web browser for to locate the resource.

include() helps you to address other URLconfs. so in the main directory, you can easily 
plug-in urls of other apps. You should always use include() when you include other URL patterns. admin.site.urls is the only exception to this.

sample code for the above rule:

urlpatterns = [
    path('zenmind/', include('zenmind.urls')), # zenmind's urls.py file is plugged into the code
    path('admin/', admin.site.urls), 

path() this function has four arguments. 
 -route:django searches the requested pattern in django.urls.path() and/or django.urls.re_path() instances
and compare requested url in this list one by one. 
 -view: when requested url is found by django, it calles the specified view function 
with HttpRequest.
  -kwargs and name can also be used. but these are not must. with kwargs, you can pass keywords to the target view.
with name you can name your url. this way you can change your url pattern by changing a single file.

source: https://docs.djangoproject.com/en/4.1/topics/http/urls/
	https://docs.djangoproject.com/en/4.1/intro/tutorial01/


## PART 2 OF TUTORIAL

Installing MySql

Best way is to download installer.

Installer is 32 bit, can also install 64 bit version.

Community edition is open source and free.

https://www.dataquest.io/blog/install-mysql-windows/

followed the installation steps on the above resource.

mysql is selected. version 8.0.31

as a storage engine, InnoDB is selected. If you restart MySql, autoincrement counter is lost.

 -autoincriment is used for generating a unique number for every new record. this is a key column.


database api is short of database application programming interface. this is an interface and a
library that helps Python connect to database server.

source:https://www.educative.io/answers/how-database-api-works

mysqlclient is selected as api driver.

https://pypi.org/project/mysqlclient/ -> downloaded from this page.
installed by pip install mysqlclient
version 2.1.1

by workbench, created 573db
source: https://blog.devart.com/creating-a-new-database-in-mysql-tutorial-with-examples.html#create-database-with-mysql-workbench


views.py file is edited:

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'mydb',
        'USER': 'root' ,
        'PASSWORD': 'admin',
        'HOST':'localhost',
        'PORT':'3306',
    }
}

TIME_ZONE = 'Europe/Amsterdam'

list of valid time zones: https://i.stack.imgur.com/JJmzp.png

in the settings.py -> one can also change the languague. use LANGUAGUE_CODE = 'de-ch'

and the list of available languagues: https://github.com/django/django/blob/main/django/conf/global_settings.py

run two commands.
	1-python manage.py makemigrations
	2-python manage.py migrate

source: https://www.geeksforgeeks.org/how-to-integrate-mysql-database-with-django/

to deploy the site in pythonanywhere go back to this note and apply the settings:
https://tutorial.djangogirls.org/en/django_start_project/

## PART 3 OF HOMEWORK - CREATING A POST MODEL

here we started to create the spaces screen. 
the first attempt is to make a mock-up of a post.
has four data fields related with a post.

	author -> item_owner
	text -> item_url
	created_date -> item creation date
	flag -> item flag #1  olarak degistirildi.

more to be added here in the coming weeks.
to add new data fields: https://docs.djangoproject.com/en/3.2/ref/models/fields/#field-types
use the above source.

def publish(self): -> def means we are defining a function/model. publish is the name of the
model

first we created the model for a post.
than with python manage.py makemigrations zenmind-> prepared the migrations
and finally python manage.py migrate zenmind ->post the migrations to database

## PART 4 OF HOMEWORK - CREATION OF ADMIN

in the zenmind directory, within admin.py ->

from django.contrib import admin
from .models import Post -> imported the Post model

admin.site.register(Post) -> registered the Post model

python manage.py createsuperuser -> created superuser
username: user573
email address: fluentum@gmail.com
password: 1234eren

## PART 5 OF HOMEWORK - GIT REPOSITORY

.gitignore file was created in project573 folder

inside of the file: https://tutorial.djangogirls.org/en/deploy/ <- can be seen here

learn if you should add mysql into the .gitignor file or not.


https://docs.github.com/en/get-started/importing-your-projects-to-github/importing-source-code-to-github/adding-locally-hosted-code-to-github

download github cli -> https://github.com/cli/cli#installation


use the below selected options and command to authenticate the cli in your command line.
https is the preset value. 
then enter the password and user name.
select the login with a web-browser. 
a new page is opened. 
enter the 8 digit code which you copied from cmd screen. 

C:\Users\pj2368>gh auth login
? What account do you want to log into? GitHub.com
? What is your preferred protocol for Git operations? HTTPS
? Authenticate Git with your GitHub credentials? Yes
? How would you like to authenticate GitHub CLI? Login with a web browser

added the base directory  -> git init -b main
committed all the files in the project -> git add . && git commit -m "initial commit"



-------------
## PART XX OF HOMEWORK - ADDING ADMIN AND USER LOG-IN -> This will be used later.

source:https://tutorial-extensions.djangogirls.org/en/authentication_authorization

in the views.py -> from django.contrib.auth.decorators import login_required

this decorator is imported. it helps to bring-in the requested libraries.

to use the decorator, add '@login_required' before the def call of each view.

https://docs.djangoproject.com/en/3.2/ref/contrib/admin/
----------------