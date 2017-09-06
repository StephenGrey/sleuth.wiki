
**Installation**  
(Linux / Mac)

CREATE A PYTHON2 VIRTUAL ENVIRONMENT
pip install virtualenv 
virtualenv env   (creates an environment named ‘env’)
source env/bin/activate  #activates the environment ; do this every time

INSTALL PACKAGES
pip install bs4
pip install pysolr  
pip install Django

CREATE MODELS/DATABASE IN DJANGO
within virtual environment, navigate to wwwsearch  
python manage.py makemigrations  
python manage.py migrate  
python manage.py createsuperuser  #give yourself access to the database via admin site  

TEST RUN
within virtual environment, navigate to wwwsearch  
python manage.py runserver #run on local host  
python manage.py runserver 0:8000 #opens the server to external access (subject to firewall restrictions, and adding ip address to 'remote hosts' in settings.config )  

