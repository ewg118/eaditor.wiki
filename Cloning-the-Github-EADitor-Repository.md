The EADitor Github repository must be cloned onto the server and a symlink placed into the Orbeon apps folder in order to finally deploy the application. If you choose to download the zip file from Github instead of cloning, skip to step 4. You may wish to fork the repository and clone from that.

1. [Install Git](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-14-04) (It may be necessary to add SSH public keys for servers into user accounts in Github).
1. The repository may be cloned anywhere on the server, but I have always preferred to create `/usr/local/projects`
1. After creating /usr/local/projects, do a `git clone git@github.com:ewg118/eaditor.git` to clone the repository within this location.
1. Create a symlink within $TOMCAT_HOME/webapps/orbeon/WEB-INF/resources/apps/ to /usr/local/projects/eaditor (or wherever you cloned the repository)
1. Navigate to eaditor/solr-home/4.10 and create a 'data' folder. Change the owner of this folder to tomcat7:tomcat7, e.g., `sudo chown -R tomcat7:tomcat7 /usr/local/projects/eaditor/solr-home/4.10/data` so that Solr can read and write to it. Substitute the folder name as necessary.

After following these instructions (and the steps that follow for deploying eXist, Solr, and establishing Tomcat authentication), the home page of the public user interface will be available at http://servername:8080/orbeon/eaditor/ and the admin panel will be available at http://servername:8080/orbeon/eaditor/admin/

**Note:** The folder name within solr-home corresponds to the Solr version. There may be minor differences in the schema.xml and solrconfig.xml file between versions.
    