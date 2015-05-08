## Initial Setup

### User & password

* **Change root password**   
`passwd root`

* **Create your user**    
`adduser newuser`

* **Add your user in the sudoers**     
To be able to become root by typing Sudo and your password   

`sudo adduser <username> sudo`

### SSH 

* **Change ssh configuration** 

* **Copy your public key to authorized keys** To connect to the server via ssh without password

* **Generic the server public key**

* **Copy server keys on remote server or services** (github, other server...)

### Environment 

* **Install Vim**

`apt-get install vim`

### Git

* **Installation of git**

`apt-get install git`

* **Set up of git identifier** (necessary to push)

`git config --global user.email "lucas.sebastien@gmail.com"`
`git config --global user.name "Sebastien Lucas"`

* **Set vim as the default text editor** (necessary to do merge for example)

***

## Languages

### Node

* **Installation of node.js**

`apt-get install nodejs`

* **Installation of [NPM](https://www.npmjs.com/)** (To download node librairies)

`apt-get install npm`

* **Installation of [forever](https://github.com/foreverjs/forever)** (To keep the node process active)

`npm install forever -g`

* **Fix possible installation problems**

     * http://stackoverflow.com/questions/26320901/cannot-install-nodejs-usr-bin-env-node-no-such-file-or-directory

### Lamp (Linux - Apache - Mysql - Php)

* **Install Lamp**        
`sudo apt-get install apache2 php5 mysql-server libapache2-mod-php5 php5-mysql`


#### Apache

* **Activate [mod_rewrite](http://www.apache-mod-rewrite.fr/verification-installation-mod-rewrite
)** To allow url rewriting        
 
````
ln -s /etc/apache2/mods-available/rewrite.load /etc/apache2/mods-enabled/rewrite.load
service apache2 restart
````

#### Php

* **Install Curl** 
```
apt-get install php5-curl
/etc/init.d/apache2 restart
```

#### Mysql

***

## Security - Backup - Monitoring

### Securisation 

#### ssh config

#### Iptables

#### Fail2ban

#### Rkhunter

### Cron 


### Backup


### Monitoring 

* **enable smartd for disk monitoring** to detect disk failures
http://doc.ubuntu-fr.org/smartmontools   

`apt-get install smartmontools`



###