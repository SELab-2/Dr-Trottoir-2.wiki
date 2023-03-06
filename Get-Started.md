This page explains how to get started with this project.
All development and deployment will use [docker compose](https://docs.docker.com/compose/).

# Starting Development

### Start and build docker containers

- Navigate to the project root
- Run `docker-compose up -d --build`

Surf to `localhost:3000` and `localhost:8000` to check if everything is working.

This will do the following things:
- Start django in development mode
- Init and start the postgres database
- Start Next.js in development mode
- Make any migrations
- Create a superuser with login `admin@admin.com` and password `admin`
- Automatically update if any changes are made to the code

# Starting Deployment

### Start and build docker containers

- Navigate to the project root
- Run `docker-compose -f docker-compose.prod.yml up -d --build`

Surf to `localhost` and `localhost/admin` to check if everything is working.

This will do the following things:
- Start gunicorn to host the deployed version of the django project
- Build and start the next.js server (this hosts it's own static files)
- Init and start the postgres database
- Start nginx

You will still need to manually do the following things:
- Make superusers `python manage.py createsuperuser`
- Make migrations `python manage.py migrate`
- Collect the Django static files `python manage.py collectstatic`

# Shuting down containers

`docker-compose down` to stop all containers.

`docker-compose down -v` to stopall containers and clear the database.
