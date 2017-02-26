# Spine
> Multiple systems configuration manager

## About
Spine is basicaly simmilar to cpanel but it offers some few more features, that CPanel doesn't. Spine can be spread on many systems, it's easy to use and deploy in cloud environments like Amazon AWS or OpenStack.
## Architecture
![Spine - Architecture](http://spine.angrybits.pl/wp-content/uploads/2016/06/Spine-architektura.jpg)
## Requirements
### Libraries
Spine-agent requires mysqlclient and libgtop libraries to run. System architecture expects that one host will act as a server for a bunch of other hosts. On such host you need to install LAMP environment.
### Hosts configuration
