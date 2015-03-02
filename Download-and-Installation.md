WORK IN PROGRESS:

Install java 1.7
Install apache tomcat 8
Install mongodb 

http://docs.mongodb.org/manual/installation/

Configure a user to use a mongo database with opencga.
Create database to use with opencga catalog

Configure environmet variable OPENCGA_HOME
export OPENCGA_HOME=/mnt/httpd/bioinfo/opencga_0.4.0

mkdir /mnt/httpd/bioinfo/opencga_0.4.0
copy  analysis bin conf libs to /mnt/httpd/bioinfo/opencga_0.4.0/
mkdir /mnt/httpd/bioinfo/opencga_0.4.0/sessions
mkdir /mnt/httpd/bioinfo/opencga_0.4.0/user

Check configuration in /mnt/httpd/bioinfo/opencga_0.4.0/conf/catalog.properties
Check configuration in /mnt/httpd/bioinfo/opencga_0.4.0/conf/analysis.properties