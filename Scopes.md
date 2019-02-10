The scope is a JavaScript object with properties and methods, which are available to both the view and the controller. You can
* define scope properties and methods in the controller
* assign values to scope properties in the view (as html tag attributes of directives)
* reference scope properties in the view with {{}} expressions
* call scope methods from the view, e.g. on click

Scopes within an application are hierarchical, with child scopes inheriting properties and methods from the parent scope via JavaScript prototypical inheritance. The scope hierarchy is related to the DOM hierarchy; certain directives(ng-controller and ng-repeat) create a new scope, which is associated with the directive's tag and all its children tags. Custom directives do not create a new scope by default, but they may. Components (an opinionated directive introduced in later versions) create a new scope by default, which is 'isolate', meaning that it does not inherit from the parent scope.

A note on two-way data binding:
>Data-binding in AngularJS apps is the automatic synchronization of data between the model and view components.[...]When the model changes, the view reflects the change, and vice versa.  

Two-way data-binding is established by adding the ng-model directive as an attribute to an HTML input tag.
Also see https://docs.angularjs.org/guide/interpolation for how {{}} works.  
 
Two-way data-binding:
```
<div ng-app="myApp" ng-controller="myCtrl">
  <!-- whatever you type in one input appears in the other -->
  Name: <input ng-model="name">
  Name2: <input ng-model="name">
</div>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
  $scope.name = "John Doe";
});
</script>
```

A scope property created by an ng-model directive:
```
<div ng-app="">
 <p>Input something in the input box:</p>
<p>Name : <input type="text" ng-model="name" placeholder="Enter name here"></p>
<h1>Hello {{name}}</h1> <!-- changes to whatever you type into the input -->
</div>
```

Another example:
```
var myApp = angular.module('myApp',[]);

myApp.controller('DoubleController', ['$scope', function($scope) {
  $scope.double = function(value) { return value * 2; };
}]);
```
```
<div ng-controller="DoubleController">
  <!-- {{ double(num) }} updates when you change the input -->
  Two times <input ng-model="num"> equals {{ double(num) }}
</div>
```

A rare competent writeup on scope
https://www.3pillarglobal.com/insights/angularjs-understanding-directive-scope

https://docs.angularjs.org/guide/scope#scope-hierarchies

In the view, you do not use the prefix $scope, you just refer to a propertyname, like {{carname}}.
From https://stackoverflow.com/a/13033249/9226401
> Now, the '@' notation means that the evaluated value in the attribute will automatically get bound into your scope for the directive. So, <my-directive foo="bar" /> would end up with the scope having a property called foo that holds the string "bar". You could also do something like <my-directive foo="{{bar}}" And then the evaluated value of {{bar}} will be bound to the scope. Since attributes are always strings, you will always end up with a string for this property in the scope when using this notation.
> 
> The '=' notation basically provides a mechanism for passing an object into your directive. It always pulls this from the parent scope of the directive, so this attribute will never have the {{}}. So, if you have <my-directive foo="bar" /> it will bind whatever is in $scope.bar into your directive in the foo property of your directive's scope. Any change's you make to foo within your scope will be reflected in bar in the parent scope, and vice versa.