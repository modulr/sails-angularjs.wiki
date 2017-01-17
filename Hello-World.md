##How to Create Hello World
The simplest use of modulr is as follows:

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

You need create model file `modulr/api/api/models/hello.js`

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

You need create controllers file `modulr/api/api/controllers/helloController.js`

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

You need create folder `modulr/app/app/modules/helloWorld/`

After create main file `hello.module.js`

```js
// modulr/app/app/modules/helloWorld/hello.module.js

(function(){
  'use strict';

  angular
  .module('helloWorld', [])
  .config(['$stateProvider', function($stateProvider){

    // Create routes
    $stateProvider
    .state('hello', {
      parent: 'layout',
      url: '/hello',
      templateUrl: 'app/modules/helloWorld/hello.html',
      controller: 'HelloCtrl'
    });

  }]);

}());
```

#####Controller

You need create folder `modulr/app/app/modules/helloWorld/controllers/`

You need create controller file `helloController.js`

```js
// modulr/app/app/modules/helloWorld/controllers/helloController.js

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

You need create folder `modulr/app/app/modules/helloWorld/views/`

You need create view file `hello.html`

```html
<!-- modulr/app/app/modules/helloWorld/views/hello.html -->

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

You need add module `helloWorld` in `modulr/app/app/app.js`

```js
// modulr/app/app/app.js

(function(){
  'use strict';

  angular
  .module('modulr', [
    // Modules
    'helloWorld',
  ]);

}());
```