###Contents

1. [Estructure](#estructure)
2. [Create module](#create-module)
  - [Backend](#backend)
    - [Model](#model)
    - [Controller](#controller)
  - [Frontend](#frontend)
    - [Main](#main)
    - [Controller](#controller)
    - [View](#view)
3. [Add module](#add-module)

##Estructure

```
modulr/
├── api/  ->  is Backend (API Restful) with Sailsjs
└── app/  ->  is Frontend (SPA) with Angularjs
```

##Create Module

###Backend

####Estructure

```
modulr/
├── api/
   └── api/
      ├── controllers/
      └── models/
└── app/

```

####Model
You need create model file "hello.js" in `modulr/api/api/models/`

```js
// modulr/api/api/models/hello.js

var _ = require('lodash');

module.exports = _.merge(_.cloneDeep(require('./base')), {

  attributes: {
    name: {
      type:'string',
      defaultsTo: null
    },
    lastName: {
      type:'string',
      defaultsTo: null
    }
  }

});
```

See more in [Sails models](http://sailsjs.org/documentation/concepts/models-and-orm)


###Controller
You need create controllers file "helloController.js" in modulr/api/api/controllers/

```js
// modulr/api/api/controllers/helloController.js

module.exports = {

  hi: function(req, res, cb)
  {
    res.json({hola: mundo});
  }

};
```

See more in [Sails controllers](http://sailsjs.org/documentation/concepts/controllers)


###Frontend

####Estructure

```
modulr/
├── api/
└── app/
   └── modules/
      └── helloWorld/
         ├── controllers/
         ├── views/
         └── main.js
```

####Main
You need create folder "helloWorld/" into `modulr/app/modules/`

Before create main file "hello.js" in `modulr/app/modules/helloWorld/`

```js
// modulr/app/modules/helloWorld/hello.js

(function(){
  'use strict';

  angular
  .module('modules.hello', [])
  .config(['$stateProvider', function($stateProvider){
   
    // Create routes
    $stateProvider
    .state('layout.hello', {
      url: '/hello',
      templateUrl: 'modules/helloWorld/views/hello.html',
      controller: 'HelloCtrl'
    });

  }]);

}());
```

####Controller
You need create folder "controllers/" into `modulr/app/modules/helloWorld/`

You need create controller file "helloController.js" in `modulr/app/modules/helloWorld/controllers/`

```js
// modulr/app/modules/helloWorld/controllers/helloController.js

(function(){
  'use strict';

  angular
  .module('modules.hello')
  .controller('HelloCtrl', ['$scope', function($scope){

    // Events

    // Methods

    // Watch
    
  }]);

}());
```

####View
You need create folder "views/" into `modulr/app/modules/helloWorld/`

You need create view file "hello.html" in `modulr/app/modules/helloWorld/views/`

```html
// modulr/app/modules/helloWorld/views/hello.html

<div class="page">

<div class="row">
  <div class="col-md-12">
    <div class="panel">
      <div class="panel-heading">
        <h3 class="panel-title">Hello World</h3>
      </div><!-- /.panel-heading -->
      <div class="panel-body">
        ...
      </div><!-- /.panel-body -->
    </div><!-- /.panel-->
  </div><!-- /.col -->
</div><!-- /.row -->

</div><!-- /.page -->
```

##Add module

