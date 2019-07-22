# Welcome to the vsm_backend!
We are using Django as our backend framework, so one should get familiar with it. Read its documentation [here](https://docs.djangoproject.com/en/2.2/). Our application is also containerized using docker. Read about docker and how to use it by going through [this](https://docs.docker.com/get-started/) tutorial. Docker-compose is used to deploy services such as mysql and nginx along with our django application. 

We have configured our backend mainly for two environments; Development and Production. In the development environment, docker-compose deploys the Django app on its default server with MySQL as its database. Whereas in the production environment, docker-compose deploys the Django app using production-grade Gunicorn WSGI server along with nginx as the reverse-proxy server and MySQL as its database.

## How to contribute

Install docker for your platform from [here](https://docs.docker.com/install/)

To start contributing, clone the repo and checkout develop branch.

``git clone https://github.com/tesco-vsm/vsm_backend``

``git checkout develop``

Follow [our](https://github.com/tesco-vsm/vsm_app/wiki/Branching-and-merging-strategy) branching and merging strategy to add new features.

Build the image of our application (You might need sudo).

``docker-compose build``

Now spin up the services using following. Use ``-d`` for detached mode.

``docker-compose up``

Since our application is containerized and running inside containers all commands of django/python should be prefixed with ``docker-compose exec web``. ``web`` is the container name for our Django app. For example, to apply your migrations, first, spin up the services using ``up``/``start`` command then, 

``docker-compose exec web python manage.py migrate``

Use ``docker-compose stop`` and ``docker-compose start`` to stop and start the containers.

**Note: ``docker-compose down`` will stop and remove the containers which will not help to keep data persistent next time you up the services as new volume will be used by the MySQL service instead of the previous one.**

These instructions are for running the development environment. Use ``docker-compose -f docker-compose.yml -f docker-compose.prod.yml`` instead of just ``docker-compose`` to test production environment.
