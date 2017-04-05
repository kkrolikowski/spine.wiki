# Spine
> Multiple systems configuration manager

## About
Spine is basicaly simmilar to cpanel but it offers some few more features, that CPanel doesn't. Spine can be spread on many systems, it's easy to use and deploy in cloud environments like Amazon AWS or OpenStack.
### Supported systems:
* Ubuntu (14.04, 16.04)
* Centos (6.x, 7.x)

## Architecture
![Spine - Architecture](http://spine.angrybits.pl/wp-content/uploads/2016/06/Spine-architektura.jpg)
The prime goal of Spine is to manage multiple hosts with a single web interface. It's architecture is a classic client - server design. All configuration data including apache vhosts definition or system user accounts are stored in central database. Client agents are keeping track of a configuration version while they are pushing monitoring informations to server. Configuration updates are divided into scopes. Right now there are two scopes: sysusers and apache. When you add or edit one system user, apache configuration is not sent to the client.
## Requirements
### Libraries
Spine-agent requires mysqlclient and libgtop libraries to run. System architecture expects that one host will act as a server for a bunch of other hosts. On such host you need to install LAMP environment.
### Hosts configuration
spine-agent is linked to two additional libraries: libmysqlclient and libgtop. Make sure that they are installed on every spine enabled system. Following details are spread into client and server part.
#### Client

#### Server