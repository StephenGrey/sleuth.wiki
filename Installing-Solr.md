INSTALL AND CONFIGURE A SOLR core use solr api to modify solr schema to modify field settings
update usersettings.config with details of solr core, including url and relevant field names  

**INSTALLATION**  
Solr runs on Java, so first check that Java is installed.

Download Java, and follow instructions to install.  
https://www.java.com/en/download/help/download_options.xml  
At command line, check it is functioning:  
**java -version**  
(response should be 1.8 or higher)  
  
Download Solr, available from Apache http://lucene.apache.org/solr/
simple install instructions:  
https://lucene.apache.org/solr/guide/6_6/installing-solr.html  

simple instructions to launch the server:
https://lucene.apache.org/solr/guide/6_6/running-solr.html
(Typically: navigate to the folder where you've installed solr, then type
**bin/solr start**  
The response should be something like:  
_Started Solr server on port 8983 (pid=60762). Happy searching!_  
  
Check solr is operating and configure solr by connecting to solr web interface:  
http://localhost:8983/solr/#/  
  
**CREATE A SOLR CORE (INDEX)**  
To get up and running, you will need a properly-configured Solr index, known as a core.  
The simplest way is to copy an existing pre-configured core, and then populate it with documents. Solr cores can be cloned simply by copying the contents into solr's data folders and restarting the solr index ( **bin/solr restart** ). The new core should be automatically recognised.  
  
Alternatively, to create a new solr core that will function with SearchBox:  
  
create a blank core called 'corename'  
**./bin/solr create -c corename**  
  
in the installation folder, find the 'conf' folder where the core is configured: 
**cd ../server/solr/corename/conf**

modify solrconfig.xml (e.g. with texteditor nano solrconfig.xml
find this section and modify to make extraction engine copy all extracted content to field 'tika_content'
  
**  <requestHandler name="/update/extract"**  
                  **startup="lazy"**  
                  **class="solr.extraction.ExtractingRequestHandler" >**  
    **<lst name="defaults">**   
      **<str name="lowernames">true</str>**  
      **<str name="fmap.meta">ignored_</str>**  
      **<str name="fmap.content">_tika_content_</str>**  
      **<str name="_captureAttr">true_</str>**  
    **</lst>**  
  **</requestHandler>**  

