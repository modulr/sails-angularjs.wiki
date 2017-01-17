## Contents

- [Pre install](#pre-install)
  - [Linux Debian based](#linux-debian-based)
  - [Linux CentOS based](#linux-centos-based)
- [Install](#install)
- [Configure](#configure)
- [Start modulr](#start-modulr)
- [Estructure](#estructure)
- [Program languages](#program-languages)
- [Technologies](#technologies)



####Linux Debian based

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

######8. Install Gulp

```
$ sudo npm install -g gulp-cli
```

######9. Install Sails

```
$ sudo npm -g install sails
```




####Linux CentOS based

######1. Update OS

```
$ sudo yum upgrade
```
######2. Install basics

```
$ sudo yum groupinstall 'Development Tools'
```

######3. CentOS come with a pre-installed python, check version with:

```
$ python --version
Python 2.7.5

```

If it is not Python 2.7, you should check if python2.7 exists under /usr/bin/ and make a symbolic link to it. 


######4. Install git (it may be already installed on step 1)

```
$ sudo yum install git
```

######5. Install MongoDB

Create a /etc/yum.repos.d/mongodb-org-3.2.repo file with the following content
```
[mongodb-org-3.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-3.2.asc
```

then install it with

```
$ sudo yum install -y mongodb-org
```

######6. Install NodeJS

```
$ curl -sL https://rpm.nodesource.com/setup_4.x | bash -
$ sudo yum install -y nodejs
```

######7. Install Bower

```
$ sudo npm install -g bower
```

######8. Install Gulp

```
$ sudo npm install -g gulp-cli
```

######9. Install Sails

```
$ sudo npm -g install sails
```




######1. Clone the modulr repository

```
$ git clone https://github.com/modulr/modulr.git
```

######2. Install npm dependencies

```
~/modulr/api$ sudo npm install -g node-gyp
~/modulr/api$ npm install
~/modulr/app$ npm install
```

######3. Install bower dependencies

```
~/modulr/app$ bower install
```

> If you receive conflicts notifications please chose no. 5

```
- Prefix the choice with ! to persist it to bower.json
- ? Answer
- angular#~1.5.0 which resolved to 1.5.8 and is required by modulr-app
```




##Configure

####Configure enviroment files

```
~/modulr/api/config/env$ mv development.example.js development.js
~/modulr/app/config/env$ mv development.example.json development.json
```




##Start modulr

> First check mongo is runing, if is not you can started with:

```
$ mongod
```

######1. Start sails

```
~/modulr/api$ sails lift
```

######2. Start web server

```
~/modulr/app$ gulp
```

######3. Finaly step

*Go to [http://localhost:3000](http://localhost:3000) in you browser.*




##Estructure

####Main

```
modulr/
├── api/  ->  is Backend (API Restful) with Sailsjs
└── app/  ->  is Frontend (SPA) with Angularjs
```

####Backend

```
modulr/
└── api/
   ├── api/
      ├── controllers/
      ├── models/
      └── services/
   ├── config/
      ├── env/
      └── locales/
   ├── seeds/
   └── views/
      └── emailTemplates/
```

####Frontend

```
modulr/
└── app/
   ├── app/
      ├── helpers/
      ├── modules/
      └── sass/
   └── config/
      ├── env/
      └── locales/
```



##Program languages

- HTML5
- CSS3 with [Sass](http://sass-lang.com/)
- Javascript



##Technologies

###Server

- [Node.js](https://nodejs.org/en/) v4.3.1 LTS
- [npm](https://www.npmjs.com/) v2.14.12
- [MongoDB](https://www.mongodb.org/) v3.2.3
- [Gulp](http://gulpjs.com/) v3.9.1
- [Bower](http://bower.io/) v1.7.7
- [Git](https://git-scm.com/) v1.9.1

###Backend

- [Sails](http://sailsjs.org/) v0.12.1
- [bcrypt](https://github.com/ncb000gt/node.bcrypt.js)
- [glob](https://github.com/isaacs/node-glob)
- [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken)
- [lodash](https://github.com/lodash/lodash)
- [lwip](https://github.com/EyalAr/lwip)
- [moment](https://github.com/moment/moment)
- [passport](https://github.com/jaredhanson/passport)
- [passport-local](https://github.com/jaredhanson/passport-local)
- [rand-token](https://github.com/sehrope/node-rand-token)
- [sails-hook-apianalytics](https://github.com/mikermcneil/sails-hook-apianalytics)
- [sails-hook-email](https://github.com/balderdashy/sails-hook-email)
- [sails-mongo](https://github.com/balderdashy/sails-mongo)
- [ua-parser](https://github.com/tobie/ua-parser)


###Frontend

- [Angular](https://angularjs.org/) v1.4.5
- [Bootstrap](http://getbootstrap.com/) v3.3.5
- [Angular Chart](http://jtblin.github.io/angular-chart.js)
- [Angular Moment](https://github.com/urish/angular-moment)
- [Angular Translate](https://angular-translate.github.io/)
- [Angular UI Router](http://angular-ui.github.io/ui-router/site/#/api/ui.router)
- [Angular UI Tree](http://angular-ui-tree.github.io/angular-ui-tree/#/basic-example)
- [Animate.css](https://daneden.github.io/animate.css/)
- [Font Awesome](http://fontawesome.io/)
- [Modulr Angular Datepicker](http://modulr.io/components/mdr-angular-datepicker/)
- [Modulr Angular File](http://modulr.io/components/mdr-angular-file/)
- [Modulr Angular Select2](http://modulr.io/components/mdr-angular-select2/)
- [ngTagsInput](http://mbenford.github.io/ngTagsInput/)
- [ngTasty](http://zizzamia.com/ng-tasty/)
- [password-generator](https://github.com/bermi/password-generator)
- [Smoke](http://alfredobarron.github.io/smoke/#/)
- [Chart.js](http://www.chartjs.org)


