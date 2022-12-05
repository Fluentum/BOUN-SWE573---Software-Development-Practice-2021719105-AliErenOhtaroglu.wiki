# Steps followed

PART 1 OF TUTORIAL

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


PART 2 OF TUTORIAL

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

PART 3 OF HOMEWORK - CREATING A POST MODEL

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

PART 4 OF HOMEWORK - CREATION OF ADMIN

in the zenmind directory, within admin.py ->

from django.contrib import admin
from .models import Post -> imported the Post model

admin.site.register(Post) -> registered the Post model

python manage.py createsuperuser -> created superuser
username: user573
email address: fluentum@gmail.com
password: 1234eren

username: TestUser
email address: fluentum@gmail.com
password: 1234eren

PART 5 OF HOMEWORK - GIT REPOSITORY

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
PART XX OF HOMEWORK - ADDING ADMIN AND USER LOG-IN -> This will be used later.

source:https://tutorial-extensions.djangogirls.org/en/authentication_authorization

in the views.py -> from django.contrib.auth.decorators import login_required

this decorator is imported. it helps to bring-in the requested libraries.

to use the decorator, add '@login_required' before the def call of each view.

https://docs.djangoproject.com/en/3.2/ref/contrib/admin/

----------------

PART 5 OF HOMEWORK - USING TEMPLATE FOR VIEWS

created a template folder within ZenMind folder
and then created two html files. one is for about, other is for zenmind.

populated the home.html with basic code

class ZenmindConfig(AppConfig): -> use this ZenMindConfig, this is in the apps.py
'zenmind.apps.ZenmindConfig', -> this is to be put under Installed_Apps headline, in settings.py

now under views.py instead of returning a HttpResponse, functions are returning renders -> 'zenmind.apps.ZenmindConfig',
a view should either return this https, or an exception.

you can pass the dictionary from view to templates and process dictionary data there.

after populating dictionary, use 'context' to pass data to view.

later in view.py you can process this. example:
{% for post in posts %}
        <h1>{{ post.title }}</h1>
        <p>By {{ post.author }} on {{ post.date_posted }}</p>
        <p>{{ post.content }}</p>
    {% endfor %}

creating a base template will eliminate duplicate codes. 

you can extend this base template in other templates and just write the unique portion of the code.

{% extends "zenmind/base.html"%}
{% block content %}
 unique portion comes to here
{% endblock content %}

after creating base template, use bootstrap to integrate a template.

https://getbootstrap.com/docs/4.0/getting-started/introduction/#starter-template

use the above adress. make the changes in base template

the unique information in each template is put in containers.
    <div class="container">
        {% block content %}{% endblock %}
    </div>

this time while creating the models, I got the error ->  
It is impossible to add a non-nullable field 'title' to post without specifying a default. This is because the database needs something to populate existing rows.
Please select a fix:
 1) Provide a one-off default now (will be set on all existing rows with a null value for this column)
 2) Quit and manually define a default value in models.py.

I selected 1 and define the title as 'Title'

got the response ->
Migrations for 'zenmind':
  zenmind\migrations\0003_post_title.py
    - Add field title to post

you can look into this file. it is located under migrations folder.
each time you update database, the counter increase by +1. to see the latest file open the highest counter.

from the command line -> python manage.py sqlmigrate zenmind 0001
this command shows the databases structure.

python manage.py makemigrations
python manage.py migrate


daha once arayuzden yarattigimiz modelleri import ediyoruz ->
>>> from zenmind.models import Post
>>> from django.contrib.auth.models import User

C:\Users\pj2368\573project\outerfolder>python manage.py shell

>>> from zenmind.models import Post
>>> from django.contrib.auth.models import User
>>> User.objects.all()
<QuerySet [<User: user573>, <User: TestUser>]>
>>> User.objects.first()
<User: user573>
>>> User.objects.last()
<User: TestUser>
>>> User.objects.filter(username='TestUser')
<QuerySet [<User: TestUser>]>
>>> User.objects.filter(username='TestUser').first()   -> if there are more than one TestUsers this command helps
to find the first one.
<User: TestUser> 
>>> user = User.objects.filter(username='TestUser').first() -> assigned TestUser to user variable
>>> user
<User: TestUser>
>>> user.id ->shows the id of user.
2
>>> user.pk
2
>>> user = User.objects.get(id=1) ->assigned user #1 to user variable
>>> user
<User: user573>
>>> post_1=Post(title='entry 1', content='first post content', author=user) -> a post created from the console
>>> post_1.save()
>>> Post.objects.all()
<QuerySet [<Post: Post object (1)>, <Post: Post object (2)>, <Post: Post object (3)>]>   ->now we have 3 posts,
2 were created from interface.

returned back to models.py and created the _ _ method double underscore method

    def __str__(self):
        return self.title

now it is returning it's title.

>>> Post.objects.all()   ->see all posts created.
<QuerySet [<Post: Title>, <Post: Title>, <Post: entry 1>, <Post: blog 2>]>
>>> post = Post.objects.first()   ->set all the objects of the first post into post variable
>>> post.content
'https://twitter.com/isvec_kraIi/status/1588225454464532480?t=vfNVHIPxXcV0E2-1T6D_VQ&s=19'
>>> post.date_posted
datetime.datetime(2022, 11, 7, 21, 53, 48, tzinfo=datetime.timezone.utc)
>>> post.author
<User: user573>

by typing post.xxx you can reach all attributes of post.

>>> user.post_set  ->with the output of this we can run queries
<django.db.models.fields.related_descriptors.create_reverse_many_to_one_manager.<locals>.RelatedManager object at 0x000001F32BFBD660>
>>> user.post_set.all()  ->here is the query
<QuerySet [<Post: Title>, <Post: Title>, <Post: entry 1>, <Post: blog 2>]>   

>>> user.post_set.create(title='post 3', content='third post content') -> this is the second way of creating 
posts
<Post: post 3>
>>> Post.objects.all()
<QuerySet [<Post: Title>, <Post: Title>, <Post: entry 1>, <Post: blog 2>, <Post: post 3>]>

if you do not like the date format for example and want to change the way how it is displayed.

<small class="text-muted">{{ post.date_posted }}</small>  -> change this code and add filter as shown below.

  <small class="text-muted">{{ post.date_posted | date:"F d, Y" }}</small>

https://docs.djangoproject.com/en/2.0/ref/templates/builtins/#date   -> one can find django date formats here


-------------------
PART 6 OF HW - USER REGISTRATION

created a new app called users. this should be in the directory where your manage.py file exists.

1-python manage.py startapp users -> this is the command to create new app.

2-add the app to the settings.py -> 'users.apps.UsersConfig',

3-start populating the views.py of the users app ->
import UserCreation form
define register function
create an instance of the form here
return request to be available in users/register.htlml and pass form.

4-start creating the templates folders under users app folder

use crispy templates for better user experience. -> pip install django-crispy-forms

by inheriting built in UserCreationForm, a new forl called UserRegisterForm is created. this document is under
users folder and called forms.py

the benefit of this newly created form is to include email information for a user. 


-------------------
PART 7 OF HW - LOGIN LOGOUT SYSTEM

1-plug in login and logout parts into urls.py
path('login/', auth_views.LoginView.as_view(template_name='users/login.html'), name = 'login'),
path('logout/', auth_views.LoginView.as_view(template_name='users/logout.html'), name = 'logout'),

2-create login.html under users app's templates file. do the same for logout.html later on.

3-use template of forms.py. instead of sign-in for example use log in.

4-next step is to change the view according to log in check

 <!-- Navbar Right Side -->
            <div class="navbar-nav">
                {% if user.is_authenticated %}
                    <a class="nav-item nav-link" href="{% url 'logout' %}">Logout</a>
                {% else %}
                    <a class="nav-item nav-link" href="{% url 'login' %}">Login</a>
                    <a class="nav-item nav-link" href="{% url 'register' %}">Register</a>

the above code checks the user login situation. according to result shows the necessary links in sidebar.
code is located in base.html. user is built in function. 


5-user profile page creation step
profile page will be located in users app.
in views.py for users app ->
def profile(request):
    return render(request, 'users/profile.html')

created profile function, which returns users/profil... template

now create the template. 

to prevent the user seeing the profile without login, do the following
from django.contrib.auth.decorators import login_required -> import this decorator to views.py
and use command
@login_required  -> in views.py before profile function



------------
PART 8 OF HW - USER PROFILE AND PICTURE

1-create a new model ->models.py in users

within this module. use django built in models model.
and improve it with adding profile photo. in original there is no profile photo.

2-to manage profile photos you need pillow.
install via pip

3-python manage.py makemigrations
python manage.py migrate -> use those commands to reflect the changes to database

4-update admin.py file of users app

5-tested for profile photo upload

6-now use the shell to see the profile photo url. in http you use the url of photo. to display it in the
browser you pass location of image.

C:\Users\pj2368\573project\outerfolder>python manage.py shell
Python 3.10.7 (tags/v3.10.7:6cc6b13, Sep  5 2022, 14:08:36) [MSC v.1933 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from django.contrib.auth.models import User
>>> user = User.objects.filter(username='user573').first()
>>> user
<User: user573>
>>> user.profile
<Profile: user573 Profile>
>>> user.profile.image
<ImageFieldFile: profile_pics/IMG_3425.JPG>
>>> user.profile.image.height
3024
>>> user.profile.image.url
'/profile_pics/IMG_3425.JPG'  ->this is the url of photo

profile pics is saved in a file called profile pics in the same directory with manage.py of main project

7-now we need to make configuration. then ourwebsite will find the photos when needed.

start with settings.py in project folder

MEDIA_ROOT = os.path.join(BASE_DIR, 'media') #media root will be in our base directory. uploaded photo location
MEDIA_URL = '/media'  #how to access image in browser

8-to display the profile photos -> work on profile.html model
using bootstrap libraries and base model which we created update the file.

while deploying the project you can not use media root. consult to 
deploying static files help document in django -> https://docs.djangoproject.com/en/2.1/howto/static-files/#serving-files-uploaded-by-a-user-during-development
into the urls.py file,

from django.conf.urls.static import static
from django.conf import settings
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)


9-by using signals, now we are setting the default profile photo into every user which is newly created
and has no profile photo

signals.py should be in users directory. in this signals file, first time we used sending and receiving 
signals

from django.db.models.signals import post_save
from django.contrib.auth.models import User
from django.dispatch import receiver
from .models import Profile

@receiver(post_save, sender=User)
def create_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)

-> post_save function send signal. create_profile takes all arguments and creates an instance.

@receiver(post_save, sender=User)
def save_profile(sender, instance, **kwargs):
    instance.profile.save()


------------------
PART 9 OF HW - UPDATE USER PROFILE

1-update forms.py so that there is a userupdateform. below classes will help to update 
username, email, image

class UserUpdateForm(forms.ModelForm):
    email = forms.EmailField()

    class Meta:
        model = User
        fields = ['username', 'email']

class ProfileUpdateForm(forms.ModelForm):
    class Meta:
        model = Profile
        field = ['image']

2-updated views.py of users

from .forms import UserRegisterForm, UserUpdateForm, ProfileUpdateForm

@login_required
def profile(request):
    u_form = UserUpdateForm()
    p_form = ProfileUpdateForm()

-> below context helps to pass data

    context = {
        'u_form':u_form,
        'p_form':p_form
    }

    return render(request, 'users/profile.html')

3-scaling the image

--------------

PART 10 OF HW - CREATE, UPDATE & DELETE POSTS

Created a new class.

changed the post order. ->  ['-date_posted']

class PostListView(ListView):
    model = Post
    template_name = 'zenmind/home.html'
    context_object_name = 'posts'
    ordering = ['-date_posted']


created a detailed view of a post. use list view but do not use loop.


-------------------------
PART 11 OF HW - DOCKER INSTALLATION AND DOCKERIZING

1-Check the hyper-v is enabled, check windows version
https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/reference/hyper-v-requirements

2-then follow the below document to install docker
https://learn.microsoft.com/en-us/virtualization/windowscontainers/quick-start/set-up-environment?tabs=dockerce

3-download docker
https://docs.docker.com/desktop/install/windows-install/

4-create a docker account
https://hub.docker.com/signup/






