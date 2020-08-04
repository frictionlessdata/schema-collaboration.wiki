This Wiki is to document the progress of one of the Tool Fund 2020 Schema Collaboration: https://frictionlessdata.io/blog/2020/07/16/tool-fund-polar-institute/

This is not the documentation of the project (it will be in https://github.com/frictionlessdata/schema-collaboration/documentation) but notes on how the project is progressing, what's done, what's next.

# Log
## Day 1 (04/08/2020)
Setting up the basic Django project and basic infrastructure.

In order to have an accessible installation for demos (or for myself) I've chosen to use the free Beginner account on Python Anywhere. Another free option was Heroku but Python Anywhere doesn't require any specific tooling and seems closer to a standard system.

Fun enough: I started working on schema-collaboration the day that Django 3.1 has been released.

DONE:
 * Create the Django project, setup Pycharm, create a quick homepage with Bootstrap4
 * Get familiar with Python Anywhere deployments: how to pass environment variables that changes between dev and Python Anywhere, Git version display, static files, etc.
 * See the application deployed on https://carles.eu.pythonanywhere.com/

# Pending infrastructure
Some tasks to be done soon:
 * Setup unit tests
 * Setup Github Actions to execute the unit tests + badges for code coverage
 * Setup local Mariadb/Mysql for the application
 * Setup Python Anywhere Mariadb/Mysql