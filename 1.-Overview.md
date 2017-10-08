PROJECT AIM: provide a simple-to-install front end to exploit the capacity of Big Data search engines like Solr. The use case: is a journalist or analyst seeking a quick dive into mass of dirty data.
This is an interim experimental working solution, while other more sophisticated projects continue to develop and become more accessible to less technical users.

Using Django and Python2, SearchBox provides a web interface to search a Solr index, as well as - for admin users - to bulk scan documents into that index.
It uses Solr's built-in integration with the Tika extraction engine to allow auto-extraction of a folder of documents, but can also used to search an index built with the [ICIJ extract](https://github.com/ICIJ/extract) project. The aim is to fully converge the extraction with this project.

There are many other ways to achieve this task, e.g. by using [Blacklight](http://projectblacklight.org/), the OCCRP's[Aleph](https://github.com/alephdata/aleph) or the New York Times's [Stevedore](https://t.co/eRVRLaHytQ). Check out these other solutions. The aim here is something simpler, to deliver a solution 'out of the box'. 

SECURITY NOTE: any web interface installed on a public-facing server will need to be appropriately secured. Such security is necessary layer over this project.


**Installation**  
(Linux / Mac)  

CREATE A PYTHON2 VIRTUAL ENVIRONMENT  
pip install virtualenv   
virtualenv env   (creates an environment named ‘env’)  
source env/bin/activate  #activates the environment ; do this every time  

INSTALL DEPENDENCIES  
pip install bs4  
pip install pysolr    
pip install Django  

CREATE MODELS/DATABASE IN DJANGO  
within virtual environment, navigate to wwwsearch    
python manage.py makemigrations   #this makes files necessary to update database
python manage.py migrate #this makes creates / updates database
python manage.py createsuperuser  #give yourself access to the database via admin site  

SETTINGS 
in wwwsearch folder make a file 'usersettings.config'
example settings to use in 'usersettings.config.example' (loaded by default if usersettings.config not present) 

INSTALL AND CONFIGURE A SOLR core
use solr api to modify solr schema to modify field settings  
update usersettings.config with details of solr core, including url and relevant field names  
See <https://github.com/StephenGrey/searchbox/wiki/Installing-Solr>

TEST RUN
within virtual environment, navigate to wwwsearch  
python manage.py runserver #run on local host  
python manage.py runserver 0:8000 #opens the server to external access (subject to firewall restrictions, and adding ip address to 'remote hosts' in settings.config )  

