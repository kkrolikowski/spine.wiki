# Spine Libraries
spine-agent is linked to two additional libraries: libmysqlclient and libgtop. Make sure that they are installed on every spine enabled system. Libraries installation topic is covered in details in Readme on the project github page.
# Spine agent running
Before you will be able to run an agent binary it's necessary to prepare configuration file.
## Configuration file
Configuration file should be saved in /etc/spine-agent.conf. This path is hardcoded into binary, but if you pick some other path and filename you are able to provide it as the first argument to spine-agent.
```
# Plik konfiguracyjny agenta
# Nalezy go skopiowac do /etc
#
##### Global ########
# Tryb pracy: clinet/server
mode=client
# Port na ktorym dziala client i serwer
agent_port=2016
# Sciezka do pliku z logami
log=/var/log/spine-agent.log
#
##### Client ########
# Host na ktorym dziala serwer (client only)
agent_host=demo-server-ubuntu.lan
#
##### Server ########
# Namiary na baze danych (server only)
dbhost=localhost
dbname=spine
dbuser=spine
dbpass=superSecret
```
Configuration file is split into three sections: Global, Client and Server which will be covered in details here.
### Section: Global
### Section: Client
### Sectiion: Server

# Ubuntu
## Apache setup
### Installation and running
Please ensure that you have apache2 package installed and running. If not, please issue below command:
```
sudo apt-get install apache2
``` 
Installation scripts should run apache service automatically. If not you can issue these commands to start service and check if it is operational.
```
sudo systemctl start apache2
sudo systemctl status apache2
```
### Additional configuration
Default apache configuration does not have **authz_groupfile** module enabled. You have to do it manually and restart apache. This module is required if you want to have password authentication enabled on your vhosts.
```
sudo a2enmod authz_groupfile
sudo systemctl restart apache2
```
# Centos
## Apache setup
### Installation and running
Please ensure that you have httpd package installed and running. If not, please issue below commands:
```
sudo yum install httpd
sudo systemctl start httpd
```
### Additional configuration
If you plan to use **Indexes** Option directive on Centos you have to edit (or remove?) file: **"/etc/httpd/conf.d/welcome.conf"** which contains below fragment
```
<LocationMatch "^/+$">
    Options -Indexes
    ErrorDocument 403 /.noindex.html
</LocationMatch>
```
This configuration actually disables Indexing in every file included from conf.d subdirectory. Keep in mind, that every apache upgrade restores this file to it's previous form.