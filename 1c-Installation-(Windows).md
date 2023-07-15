(**Windows**) Tested with Windows 7 Professional and Windows 10.

## DOWNLOAD
Using the command line, make a project directory (e.g. 'Sleuth') and navigate to it.
Download the latest version of Sleuth, either by downloading the 'zip' file and unpacking it or, better, to stay up-to-date, use git:

    > git clone https://github.com/StephenGrey/sleuth.git`

## INSTALL PYTHON
**Install Python 3**
Add Python path and also the Scripts folder to the Windows PATH environment variable.

(Control Panel\System and Security\System - Advanced system settings  - Environment Variables )

e.g.

`;C:\python37;C:\python37\Scripts;`
Test python by opening Terminal and typing 'Python' at the prompt.

**Install a python virtual environment**
At a command prompt:
    > pip install virtualenv`
Navigate where you want to install Sleuth and the environment, and launch the environment with:

    > env\Scripts\activate'

(You will need to do this every time you run Sleuth.)

Install the dependencies:

    > pip install requests
    > pip install bs4
    > pip install Django==1.11
    > pip install iso8601
    > pip install future
    > pip install PyPDF2

Copy the example settings file:

    > copy usersettings.config.example usersettings.config

Edit this  `usersettings.config` file to set the `collectionbasepath`. This directory should have subdirectories containing sets of documents you want to search.

Now navigate to the `wwwsearch` directory. Set up the database:

    > python manage.py makemigrations

    > python manage.py migrate


## INSTALL JAVA AND SOLR 

Next we need to set up Solr. Solr requires Java version 1.8 or above. [It can be downloaded here.](https://www.java.com/en/download/help/download_options.xml) To check all is well, run:
    > java -version

In Windows, solr needs to know where java is located; navigate to this folder: sleuth\solr\solr-7.2.0\bin
Rename solr.in.cmd.original to solr.in.cmd and edit to include a link to the java home directory:


`REM By default the script will use JAVA_HOME to determine which java`

`REM to use, but you can set a specific path for Solr to use without`

`REM affecting other Java applications on your server/workstation.`

`**set SOLR_JAVA_HOME="C:\Program Files (x86)\Java\jre1.8.0_144**"`


Then back in the main Sleuth directory you can launch Solr:

    > lsolr start

To check it is running correctly go to http://localhost:8983/solr and you should see the Solr web interface.

(When you need to stop Solr, run the same command, but substitute `stop` at the end. You can also use `lsolr status`)

## INSTALL TESSERACT

To perform OCR (optical character recognition) of image files, including image files embedded in PDF, you will need the Tesseract OCR software. 

[Download the Windows version here](https://github.com/UB-Mannheim/tesseract/wiki)

You will also need to add the installation path to the Tesseract installation directory your PATH variable, as above, for example:

`;C:\Program Files (x86)\Tesseract-OCR`

## INSTALL ICIJ EXTRACT
At this point you can optionally set up the [ICIJ Extract](https://github.com/ICIJ/extract) project as more accurate method of extracting searchable text from files. Clone that repository and compile it using their instructions. You will end up with a Jar file inside the `target` directory. Back in the Sleuth settings set `extractpath` to the full path to that Jar.


## SETUP SLEUTH

To set up indexing, you can run a Quick Setup or Manual Setup

**Quick Setup:**

(This will create a user, usergroups, and a sample index for you)
use: 

    > python wwwsearch\manage.py setup`

Now to run Sleuth:

    > launch

It is also possible to run Sleuth open to external access (subject to firewall restrictions, and adding the IP address to `allowed_hosts` in `usersettings.config`):

    > launch 0:8000


**Manual setup**

    > python manage.py createsuperuser

The last of which will prompt you to create a new username and password which you will need to log in later.

Now to run Sleuth:

    > launch

It is also possible to run Sleuth open to external access (subject to firewall restrictions, and adding the IP address to `allowed_hosts` in `usersettings.config`):

    > launch 0:8000

To get up and running, you will need a properly-configured Solr index, known as a core. The simplest way is to make a copy of the existing pre-configured sample core ('coreexample'.

To do this, go to the admin interface: http://localhost:8000/admin. Log in with the credentials you entered earlier.

First, create a new user group for admin users. Choose all permissions from the list that appears. Then update your own user account to be in that group

Now you can add that existing Solr core to your database. Give it a ID of 1. The core name should be `coreexample` (case sensitive). The display name can be anything.

From the admin interface you also need to add one or more new collections to be indexed. These are directories inside the collections base path you configured earlier.

You can also set up other user accounts you want to have access to Sleuth.

Now we are ready to start indexing from the documents interface: http://localhost:8000/documents.

You should see your index display name in the box at the top, and the collections you just configured listed underneath. You need to first scan for unindexed files before running an index. After that's finished click 'List files' to check the files you expect have been indexed. You will need to return to this page whenever new files are added or existing files are modified and repeat this process.

Now you are finally ready to run some searches: http://localhost:8000/ownsearch. You will need to log in again with the same credentials as before.
