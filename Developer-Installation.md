# Setting up Sal for Development

## Introduction
These instructions were written to document one collaborator's setup prior to development (Mac OS X 10.11.3). Setup on your machine may be very different. If things don't work, please ask!

## Prerequisites
First, satisfy a couple of requirements:

1. If you don't have pip, we'll use `sudo easy_install pip` to install it.
1. If you don't already have virtualenv, `pip install virtualenv`. You may want to do `pip install --user virtualenv` if you are having issues installing to the system site-packages.
1. (Kind of optional) Grab the latest PostgreSQL installer for your platform (from here)[http://www.postgresql.org/download/]. Development can use the sqlite3 default database, but the python packages won't install without postgresql available.

## Python Setup

1. If you are intending on sending pull requests to the project, fork Sal on GitHub.
1. `git clone <your fork's URL>`
1. Set up a virtual environment for Sal.
	1. `cd <sal repository folder>`
	2. `virtualenv venv`
1. Activate the virtual environment: `source venv/bin/activate`  (For Bash shell)
1. Install python package dependencies.
	1. `pip install -r requirements.txt`
	2. This failed on the cryptography package because it was already installed on my system. Editing <projectdir>/setup/requirements.txt to remove the version number supplied with the cryptography package allowed it to install correctly.
	3. Even though development will just use the sqlite database, the psycopg2 package needs PostgreSQL installed. After installation it was not the path, so a `PATH=$PATH:/Library/PostgreSQL/` added the install directory with `pg_config` to the path and allowed pip to finish installing the dependencies.

## Config Setup
We need to set up the development configuration.

1. Copy the `example_settings.py` file to be the active `settings.py` file: `cp sal/example_settings.py sal/settings.py`. This configures sqlite as our database.
1. `settings.py` imports `system_settings.py`. Edit `system_settings.py` to set the following items as needed:
	1. Edit the debug setting to `DEBUG = True` to enable debug mode.
	1. Set ADMINS to an administrative name and email
	1. Set TIME_ZONE to the appropriate timezone
	1. Modify DISPLAY_NAME to what you want the header to be
	1. This is enough to get you going. See [Settings.md 
(https://github.com/salopensource/sal/blob/master/docs/Settings.md) for more options in detail.

## Database Config

1. `python manage.py makemigrations`
1. `python manage.py migrate`
1. `python manage.py collectstatic`
1. Create the admin user: `python manage.py createsuperuser`

## Moment of Truth

1. Start Sal in debug mode with `python manage.py runserver`
1. Visit http://127.0.0.1:8000 in your web browser.