# Django-DRF-TodoApp

<h1 align="center">A Todo app Django project based on Django Rest Framework with Class Based Views and ViewSet
</h1>

### Overview

- [Overview](#overview)
- [Features](#features)
- [Setup](#setup)
- [Getting ready](#getting-ready)
- [options](#options)
- [Reformat and check](#reformat-and-check)
- [Bugs or Opinion](#bugs-or-opinion)

### Features

- Django LTS
- Class Based View
- Django RestFramework
- ViewSet
- User authentication
- Black
- Flake8
- Responsive Design
- Bootstrap5

### Setup

To get this repository, run the following command inside your git enabled terminal

```bash
git clone https://github.com/SobhanEyvazipoorKDZ/Django-DRF-TodoApp
```

### Getting ready

Create an enviroment in order to keep the repo dependencies seperated from your local machine.

```bash
python -m venv venv
```

Make sure to install the dependencies of the project through the requirements.txt file.

```bash
pip install -r requirements.txt
```

Once you have installed django and other packages, go to the cloned repo directory and run the following command

```bash
python manage.py makemigrations
```

This will create all the migrations file (database migrations) required to run this App.

Now, to apply this migrations run the following command

```bash
python manage.py migrate
```

### options

Project it self has the user creation form but still in order to use the admin you need to create a super user.you can use the createsuperuser option to make a super user.

```bash
python manage.py createsuperuser
```

And lastly let's make the App run. We just need to start the server now and then we can start using our simple todo App. Start the server by following command

```bash
python manage.py runserver
```

Once the server is up and running, head over to http://127.0.0.1:8000 for the App.

### Reformat and check

If you want your code to be check by pep8 and all the guide lines, there are two packages added to requirements in order to check and reformat code.
you can use it by this command:

```bash
black -l 79 . && flake8
```

### Bugs or Opinion

Feel free to let me know if you have any ideas for this repo.
