RESPA


(wrong?: pip3 install --user virtualenvwrapper)
> pip3 install virtualenvwrapper

~/.bashrc:

WORKON_HOME=$HOME/.virtualenvs
PROJECT_HOME=$HOME/development
VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
VIRTUALENVWRAPPER_VIRTUALENV=~/.local/bin/virtualenv
source ~/.local/bin/virtualenvwrapper.sh



* install postgresql if not already installed (own section)
+ check: sudo apt-get install python-pip python-dev libpq-dev postgresql postgresql-contrib





> mkvirtualenv respa
> workon respa

> pip install -r requirements.txt

<pre>
(be aware that below commands might be too ”strict”, especially you might want to give ”respa” user login rights etc (here L=nologin,R=no-createrole,S=no-superuser))
sudo -u postgres createuser -L -R -S respa
sudo -u postgres psql -d template1 -c "create extension hstore;"
sudo -u postgres createdb -Orespa respa
sudo -u postgres psql respa -c "CREATE EXTENSION postgis;"
</pre>

non-strict user:
(as postgres-user)
psql
> CREATE USER sample_user WITH PASSWORD 'sample_password';
> CREATE DATABASE sample_database WITH OWNER sample_user;

python manage.py migrate
python manage.py createsuperuser  # etc...
python manage.py geo_import --municipalities finland


copy:
https://github.com/City-of-Helsinki/django-munigeo/blob/master/munigeo/data/fi/helsinki/config.yml -->
~/.virtualenvs/respa/lib/python3.6/site-packages/munigeo/data/fi/helsinki$ pico config.yml

<pre>
python manage.py geo_import --divisions helsinki
python manage.py resources_import --all tprek
python manage.py resources_import --all kirjastot
tarvittaessa importtaa dumppi (voi vaatia migraatiot ja createsuperuser ja db:n droppaamista ennen importtia):
psql -h localhost-d respa-U respa -f file.sql
</pre>