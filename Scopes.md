The scope is a JavaScript object with properties and methods, which are available to both the view and the controller. You can
* define scope properties and methods in the controller
* assign values to scope properties in the view (as html tag attributes of directives)
* reference scope properties in the view with {{}} expressions
* call scope methods from the view, e.g. on click

Scopes within an application are hierarchical, with child scopes inheriting properties and methods from the parent scope via JavaScript prototypical inheritance. The scope hierarchy is related to the DOM hierarchy; certain directives(ng-controller and ng-repeat) create a new scope, which is associated with the directive's tag and all its children tags. Custom directives do not create a new scope by default, but they may. Components (an opinionated directive introduced in later versions) create a new scope by default, which is 'isolate', meaning that it does not inherit from the parent scope.

[see https://docs.angularjs.org/tutorial/step_06 for hierarchy diagram]

#### Isolate scope
Isolate scope can still be configured to pass it some properties/methods from the parent scope.
See https://www.3pillarglobal.com/insights/angularjs-understanding-directive-scope for a dicussion of this in the context of directives.

Key takeaway:
There are a number of ways to pass properties into a child scope and the mechanisms are unintuitive, with an inconsistent and bizarre syntax. The anugularjs bindings magically updating properties in the background makes the logic hard to reason about. To reduce the complexity, the examples below will only use components, which associate a template with a controller and have and isolate scope by default.

Lets start with an example ([plunk](https://plnkr.co/edit/uTj6iIXkdVzhNeHMEpeq?p=info) available).

heroDetail.js:
```
(function(angular) {
  'use strict';
function HeroDetailController() {
  var ctrl = this;

  ctrl.changeLocation = function(prop, value) {
    prop = 'location';
    value = Math.floor(Math.random() * Math.floor(100)) + ' Park Ave';
    ctrl.onUpdate({hero: ctrl.hero, prop: prop, value: value});
  };
}

angular.module('heroApp').component('heroDetail', {
  templateUrl: 'heroDetail.html',
  controller: HeroDetailController,
  bindings: {
    hero: '<', 
    onUpdate: '&'
  }
});
})(window.angular);
```

heroDetail.html
```
<hr>
<div>
  Name: {{$ctrl.hero.name}}<br>
  Location: {{$ctrl.hero.location}} <br>
  <button ng-click="$ctrl.changeLocation()">Change Location</button>
</div>
```


> To access any data in the parent scope requires passing the data at two places – the directive scope and the directive tag.

A plunker exploration of isolate scope and passing props from parent to child scope.  

https://plnkr.co/edit/w0nVkNRABvsWLnMbt17U?p=preview


https://docs.angularjs.org/api/ng/service/$compile#-scope-  

>@ or @attr - binds an isolate scope property to the value of a directive attribute. The result is always a string since DOM attributes are strings.  Given <my-component my-attr="hello {{name}}"> and the isolate scope definition scope: { localName:'@myAttr' }, the directive's scope property localName will reflect the interpolated value of hello {{name}}. As the name attribute changes so will the localName property on the directive's scope. The name is read from the parent scope (not the directive's scope).
>
>= or =attr - set up a bidirectional binding between a local scope property and an expression passed via the attribute attr. The expression is evaluated in the context of the parent scope. If no attr name is specified then the attribute name is assumed to be the same as the local name. Given <my-component my-attr="parentModel"> and the isolate scope definition scope: { localModel: '=myAttr' }, the property localModel on the directive's scope will reflect the value of parentModel on the parent scope. Changes to parentModel will be reflected in localModel and vice versa. If the binding expression is non-assignable, or if the attribute isn't optional and doesn't exist, an exception ($compile:nonassign) will be thrown upon discovering changes to the local value, since it will be impossible to sync them back to the parent scope.
>
>By default, the $watch method is used for tracking changes, and the equality check is based on object identity. However, if an object literal or an array literal is passed as the binding expression, the equality check is done by value (using the angular.equals function). It's also possible to watch the evaluated value shallowly with $watchCollection: use =* or =*attr
>
>< or <attr - set up a one-way (one-directional) binding between a local scope property and an expression passed via the attribute attr. The expression is evaluated in the context of the parent scope. If no attr name is specified then the attribute name is assumed to be the same as the local name.
For example, given <my-component my-attr="parentModel"> and directive definition of scope: { localModel:'<myAttr' }, then the isolated scope property localModel will reflect the value of parentModel on the parent scope. Any changes to parentModel will be reflected in localModel, but changes in localModel will not reflect in parentModel. There are however two caveats:
one-way binding does not copy the value from the parent to the isolate scope, it simply sets the same value. That means if your bound value is an object, changes to its properties in the isolated scope will be reflected in the parent scope (because both reference the same object).
one-way binding watches changes to the identity of the parent value. That means the $watch on the parent value only fires if the reference to the value has changed. In most cases, this should not be of concern, but can be important to know if you one-way bind to an object, and then replace that object in the isolated scope. If you now change a property of the object in your parent scope, the change will not be propagated to the isolated scope, because the identity of the object on the parent scope has not changed. Instead you must assign a new object.
One-way binding is useful if you do not plan to propagate changes to your isolated scope bindings back to the parent.





A rare competent writeup on scope
https://www.3pillarglobal.com/insights/angularjs-understanding-directive-scope

https://docs.angularjs.org/guide/scope#scope-hierarchies

In the view, you do not use the prefix $scope, you just refer to a propertyname, like {{carname}}.
From https://stackoverflow.com/a/13033249/9226401
> Now, the '@' notation means that the evaluated value in the attribute will automatically get bound into your scope for the directive. So, <my-directive foo="bar" /> would end up with the scope having a property called foo that holds the string "bar". You could also do something like <my-directive foo="{{bar}}" And then the evaluated value of {{bar}} will be bound to the scope. Since attributes are always strings, you will always end up with a string for this property in the scope when using this notation.
> 
> The '=' notation basically provides a mechanism for passing an object into your directive. It always pulls this from the parent scope of the directive, so this attribute will never have the {{}}. So, if you have <my-directive foo="bar" /> it will bind whatever is in $scope.bar into your directive in the foo property of your directive's scope. Any change's you make to foo within your scope will be reflected in bar in the parent scope, and vice versa.
>
>By default, the $watch method is used for tracking changes, and the equality check is based on object identity. It's also possible to watch the evaluated value shallowly with $watchCollection: use <* or <*attr
>
>& or &attr - provides a way to execute an expression in the context of the parent scope. If no attr name is specified then the attribute name is assumed to be the same as the local name. Given <my-component my-attr="count = count + value"> and the isolate scope definition scope: { localFn:'&myAttr' }, the isolate scope property localFn will point to a function wrapper for the count = count + value expression. Often it's desirable to pass data from the isolated scope via an expression to the parent scope. This can be done by passing a map of local variable names and values into the expression wrapper fn. For example, if the expression is increment(amount) then we can specify the amount value by calling the localFn as localFn({amount: 22}).