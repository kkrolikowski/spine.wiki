# Database preparation
Spine is based on MySQL database server. Before you will be able to proceed be sure that you have installed and running mysql (or. mariadb) server on your system. If you are ready, then you can create database for spine and put into it sql initial file. Sql file contains database shema and apache options needed for web interface. This file (spine-db.sql) can be found in sql subdirectory in this project.
```
mysql> CREATE database spine;
mysql> GRANT all on spine.* to 'spine'@'localhost' identified by 'superSecret'
mysql> flush privileges;
shell> mysql -u root -D spine < spine-db.sql
```
# Web interface installation
Web application is in spine-web directory. Copy its contents to desired directory on the server. This setup can be similar to the following example listing.
```
sudo cp -a spine-web/* /var/www/spine.local/htdocs/
sudo mkdir /var/www/spine.local/htdocs/templates_c
sudo mkdir /var/www/spine.local/htodcs/data
sudo chown www-data:www-data /var/www/spine.local/htdocs/templates_c
sudo chown www-data:www-data /var/www/spine.local/htdocs/data
```
