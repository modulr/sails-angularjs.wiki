- [Backend](#backend)
  - [Model](#model)
  - [Controller](#controller)
- [Frontend](#frontend)
  - [Main](#main)
  - [Controller](#controller)
  - [View](#view)
  - [Add](#add)


###Backend

#####Model

You need create model file "hello.js" in `modulr/api/api/models/`

```js
// modulr/api/api/models/hello.js

var _ = require('lodash');

module.exports = _.merge(_.cloneDeep(require('./base')), {

  attributes: {
    greeting: {
      type:'string',
      defaultsTo: "Hola mundo"
    }
  }

});
```

See more in [Sails models](http://sailsjs.org/documentation/concepts/models-and-orm)


#####Controller

You need create controllers file "helloController.js" in modulr/api/api/controllers/

```js
// modulr/api/api/controllers/helloController.js

module.exports = {

  find: function(req, res, cb)
  {
    sails.models.hello.find().exec(function(err, greeting){
      if(err) return cb(err);
      res.json(greeting);
    });
  }

};
```

See more in [Sails controllers](http://sailsjs.org/documentation/concepts/controllers)


###Frontend

#####Main

You need create folder "helloWorld/" into `modulr/app/modules/`

Before create main file "hello.js" in `modulr/app/modules/helloWorld/`

```js
// modulr/app/modules/helloWorld/hello.js

(function(){
  'use strict';

  angular
  .module('helloWorld', [])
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

#####Controller

You need create folder "controllers/" into `modulr/app/modules/helloWorld/`

You need create controller file "helloController.js" in `modulr/app/modules/helloWorld/controllers/`

```js
// modulr/app/modules/helloWorld/controllers/helloController.js

(function(){
  'use strict';

  angular
  .module('helloWorld')
  .controller('HelloCtrl', ['$scope', 'restFulService', function($scope, restFulService){

    $scope.greeting = [];

    // Events

    // Methods
    function getGreeting()
    {
      restFulService.get('hello')
      .then(function(response){
        $scope.greeting = response[0];
      });
    }

    // Watch
    getGreeting();
    
  }]);

}());
```

#####View

You need create folder "views/" into `modulr/app/modules/helloWorld/`

You need create view file "hello.html" in `modulr/app/modules/helloWorld/views/`

```html
<!-- modulr/app/modules/helloWorld/views/hello.html -->

<div class="page">

<div class="row">
  <div class="col-md-12">
    <div class="panel">
      <div class="panel-heading">
        <h3 class="panel-title">Hello World</h3>
      </div><!-- /.panel-heading -->
      <div class="panel-body">
        {{greeting}}
      </div><!-- /.panel-body -->
    </div><!-- /.panel-->
  </div><!-- /.col -->
</div><!-- /.row -->

</div><!-- /.page -->
```

#####Add

You need add module "helloWorld" in `modulr/app/modules/modules.js`

```js
// modulr/app/modules/modules.js

(function(){
  'use strict';

  angular.module('modulr.modules', [
    'dashboard',
    'helloWorld'
  ]);

}());
```

You need add scripts files in `modulr/app/index.html`

```html
<script src="modules/helloWorld/hello.js"></script>
<script src="modules/helloWorld/controllers/helloController.js"></script>
```