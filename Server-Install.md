### User & password

* **Change root password**   
`passwd root`

* **Create your user**    
`adduser newuser`

* **Add your user in the sudoers**     
To be able to become root by typing Sudo and your password   

`sudo adduser <username> sudo`

### Git

* **Installation of git**

`apt-get install git`

* **Set up of git identifier** (necessary to push)

`git config --global user.email "lucas.sebastien@gmail.com"`
`git config --global user.name "Sebastien Lucas"`

* **Set vim as the default text editor** (necessary to do merge for example)


### Node

* **Installation of node.js**

`apt-get install nodejs`

* **Installation of [NPM](https://www.npmjs.com/)** (To download node librairies)

`apt-get install npm`

* **Installation of [forever](https://github.com/foreverjs/forever)** (To keep the node process active)

`npm install forever -g`

* **Fix possible installation problems**

     * http://stackoverflow.com/questions/26320901/cannot-install-nodejs-usr-bin-env-node-no-such-file-or-directory

#### Lamp install (Linux - Apache - Mysql - Php)

