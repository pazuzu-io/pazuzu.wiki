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

# CLI tool

## Purpose of CLI tool

One word: simplicity
