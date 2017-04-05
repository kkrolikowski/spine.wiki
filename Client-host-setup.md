# Ubuntu
## Spine Libraries
spine-agent is linked to two additional libraries: libmysqlclient and libgtop. Make sure that they are installed on every spine enabled system. Following details are spread into client and server part.

```
apt-get install libmysqlclient
apt-get install libgtop-2.0-10
```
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