Pazuzu is a tool that builds Docker images from feature snippets, while
resolving all dependencies between them. One of the common use cases is
Continuous Integration environment, where jobs require specific tooling present
for building and testing. Pazuzu can significantly ease that process, by
letting user choose from a wide selection of predefined Dockerfile snippets
that represent those dependencies (e.g. Golang, Python, Android SDK, customized
NPM installs).

# Architecture diagram

![pazuzu_diagram](https://cloud.githubusercontent.com/assets/1905821/19649036/8b33f330-9a04-11e6-93bd-b01ba75e1e69.png)

This is a brief idea of the tool. Interface definitions may change, but overall structure remains more or less same.

# Definition of entities

##
## Feature

Feature is a Dockerfile snippet, a small part of a recipe. A Dockerfile comprises of one or many Features.

Example: Dockerfile describes a python Django app which requires following components to be prepared:

- Base image picked (--> this is a Feature)
- Python installed (--> this is a Feature)
- Django installed (--> this is a Feature)
- Some additional libraries installed (--> several Features)
- Run script or entrypoint defined (--> this is a Feature)

Following Dockerfile is split into Features:
```
-----------------+
FROM python:3.4
-----------------# Feature defines base image

-----------------+
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        postgresql-client
-----------------# Feature defines extra software to install

-----------------+
WORKDIR /usr/src/app
COPY requirements.txt ./
RUN pip install -r requirements.txt
-----------------# Feature defines requirements to be installed with pip

-----------------+
COPY . .
-----------------# Feature defines source code to be copied

-----------------+
EXPOSE 8000
-----------------# Feature defines port to be exposed

-----------------+
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
-----------------# Feature defines command to execute on container start
```

# CLI tool

## Purpose of CLI tool

One word: simplicity. Usage philosophy is similar to Homebrew: you have just 1 executable binary that fetches recipes from datastorage (e.g. Git repository) and builds Dockerfile out of those recipes.

In such case we can delegate all the operations related to access control, UI, feature management to external system. For instance, Github does its job a waaaaaaaay better than homemade web GUI that we could possibly build :). Also, such approach makes development super easy. All you need to do is to hack into 1 project written in 1 language. No need to embrace tons of technology stuff and spend a day trying to set up and configure CLI, UI, Database, proxies, etc.