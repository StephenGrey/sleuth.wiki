INSTALL AND CONFIGURE A SOLR core  
using solr's inbuilt web interface to modify your index's structure ('schema') to make appropriate field settings  
then update **usersettings.config** with details of the solr core, if they override the defaults set in **solrdefaults.config**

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
(download a .tgz file (Mac/Linux) or .zip (Windows)
Unpack this archive file into an installation folder (e.g. home directory)

simple instructions to launch the server:
https://lucene.apache.org/solr/guide/6_6/running-solr.html
(Typically: navigate to the installation folder where you've put solr, then type
**bin/solr start**  
The response should be something like:  
_Started Solr server on port 8983 (pid=60762). Happy searching!_  
  
Check solr is operating and configure solr by connecting to solr web interface:  
http://localhost:8983/solr/#/

Note your this SOLRURL to connect to your solr installation, in this case:  
_http://localhost:8983/solr/ _

(You need this to configure SearchBox.) 


**CREATE A SOLR CORE (INDEX)**  
To get up and running, you will need a properly-configured Solr index, known as a core.  
The simplest way is to copy an existing pre-configured core, and then populate it with documents. Solr cores can be cloned simply by copying the contents into solr's data folders and restarting the solr index ( **bin/solr restart** ). The new core should be automatically recognised.  
  
Alternatively, to create a new solr core that will function with SearchBox:  
  
create a blank core called 'corename'  
**/bin/solr create -c corename**  
  
in the installation folder, find the 'conf' folder where the core is configured:  
**cd ../server/solr/corename/conf**  

modify solrconfig.xml (e.g. with texteditor nano solrconfig.xml
find the section that configures the extract engine (search for 'solr.extraction.ExtractingRequestHandler' )
and modify to make extraction engine copy all extracted content to field 'tika_content'

```
    class="solr.extraction.ExtractingRequestHandler" >  
        <lst name="defaults">  
          <str name="lowernames">true</str>  
          <str name="fmap.meta">ignored_</str>  
          <str name="fmap.content">content</str>  
          <str name="captureAttr">true</str>   
        </lst>  
     </requestHandler>  
```
in the Solr web interface, modify the schema of your core by adding additional fields, beginning with
tika_content (tick uptions to store, but not index, field-type 'text-general')  
  
other fields to add:  
stream_size  stored/indexed/TrieLongField  
tika_metadata_content_length stored/indexed/TrieLongField  
last_modified stored/indexed/TrieDateField  
tika_metadata_last_modified stored/indexed/TrieDateField  
  
add 2 copyfields:  
FROM: stream_size  
TO: tika_metadata_content_length  
From: last_modified  
tika_metadata_last_modified  
  
This should be enough for the schema to function with extract.  
Some other fields can be added for smooth extract from some documents which generate different variable types and try to add to same field; (switch these fields to strings to overcome these errors)  
e.g. add the following as string fields:  
tiff_bitspersample  
media_white_point  
tika_metadata_media_white_point  
media_black_point  

Remember to restart the Solr server after altering any of the configuration.
**bin/solr restart  **

