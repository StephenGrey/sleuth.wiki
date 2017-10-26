(Linux / Mac)

Note: If you installed Python 2 with Homebrew, you will probably need to substitute `python2` for `python`, and `pip2` for `pip`.

First create a new virtual environment:

    $ pip install virtualenv
    $ virtualenv env

Activate the virtual environment: (You will need to do this every time you run Searchbox.)

    $ source env/bin/activate

Install the dependencies:

    $ pip install bs4
    $ pip install pysolr
    $ pip install Django

Now navigate to the `wwwsearch` directory. Set up the database:

    $ python manage.py makemigrations
    $ python manage.py migrate
    $ python manage.py createsuperuser

The last of which will prompt you to create a new username and password which you will need to log in later.

Copy the example settings file:

    $ cp usersettings.config.example usersettings.config

Inside `usersettings.config` set the `collectionbasepath`. This directory should have subdirectories containing sets of documents you want to search.

At this point you can optionally set up the [ICIJ Extract](https://github.com/ICIJ/extract) project as more accurate method of extracting searchable text from files. Clone that repository and compile it using their instructions. You will end up with a Jar file inside the `target` directory. Back in the Searchbox settings set `extractpath` to the full path to that Jar.

Next we need to set up Solr. Solr requires Java version 1.8 or above. [It can be downloaded here.](https://www.java.com/en/download/help/download_options.xml) To check all is well, run:

    $ java -version

Then back in the main Searchbox directory you can launch Solr:

    $ ./solr/solr-*/bin/solr start

To check it is running correctly go to http://localhost:8983/solr and you should see the Solr web interface.

(When you need to stop Solr, run the same command, but substitute `stop` at the end.)

Now to run Searchbox:

    $ python manage.py runserver

It is also possible to run Searchbox open to external access (subject to firewall restrictions, and adding the IP address to `allowed_hosts` in `usersettings.config`):

    $ python manage.py runserver 0:8000

To get up and running, you will need a properly-configured Solr index, known as a core. The simplest way is to use the existing pre-configured core.

To do this, go to the admin interface: http://localhost:8000/admin. Log in with the credentials you entered earlier.

There you can add that existing Solr core to your database. Give it a ID of 1. The core name should be `CoreExample` (case sensitive). The display name can be anything.

From the admin interface you also need to add one or more new collections to be indexed. These are directories inside the collections base path you configured earlier.

You can also set up other user accounts you want to have access to Searchbox.

Now we are ready to start indexing from the documents interface: http://localhost:8000/documents.

You should see your index display name in the box at the top, and the collections you just configured listed underneath. You need to first scan for unindexed files before running an index. After that's finished click 'List files' to check the files you expect have been indexed. You will need to return to this page whenever new files are added or existing files are modified and repeat this process.

Now you are finally ready to run some searches: http://localhost:8000/ownsearch. You will need to log in again with the same credentials as before.