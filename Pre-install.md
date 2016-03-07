####Linux (debian based)

######1. Update OS

```
$ sudo apt-get update
$ sudo apt-get upgrade
```
######2. Install basics

```
$ sudo apt-get install make
$ sudo apt-get install build-essential g++
```

######3. Most debian distros come with a pre-installed python but if not use this:

```
$ sudo add-apt-repository ppa:fkrull/deadsnakes
$ sudo apt-get update
$ sudo apt-get install python2.7
```

######4. Install git

```
$ sudo apt-get install git
```

######5. Install MongoDB

```
$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
$ echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
$ sudo apt-get update
$ sudo apt-get install -y mongodb-org
$ sudo service mongod status
```

######6. Install NodeJS

```
$ curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

######7. Install Bower

```
$ sudo npm install -g bower
```

######8. Install Grunt

```
$ sudo npm install -g grunt-cli
```

######9. Install Sails

```
$ sudo npm -g install sails
```