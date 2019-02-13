The scope is a JavaScript object with properties and methods, which are available to both the view and the controller. You can
* define scope properties and methods in the controller
* assign values to scope properties in the view (as html tag attributes of directives, or via text inputs with ng-model)
* reference scope properties in the view with {{}} expressions
* call scope methods from the view, e.g. on click

Scopes within an application are hierarchical, with child scopes inheriting properties and methods from the parent scope via JavaScript prototypical inheritance. The scope hierarchy is related to the DOM hierarchy; certain directives(ng-controller and ng-repeat) create a new scope, which is associated with the directive's tag and all its children tags. 
[see https://docs.angularjs.org/tutorial/step_06 for hierarchy diagram]  
Custom directives do not create a new scope by default, but they may. Directives may be declared with 'isolate' scope, meaning that it does not inherit from the parent scope. Components (an opinionated directive introduced in later versions) create an isolate scope by default. Using isolate scope is a best practice to eliminate tight coupling between components. 

#### Isolate scope  

Note: There are a number of ways to pass properties into an isolate scope and the mechanisms are unintuitive, with an inconsistent and bizarre syntax. Angular magically syncs properties in the background making the logic hard to reason about. We will try to clear things up below. To keep things simple, we use components as opposed to directives.

There are a number of ways to pass data into a component that has isolate scope. One way is through services injected into the component. The other way is to receive properties from the parent scope. To do this, you need to specify the passed property in two places:
* the component tag
* the component definition object, in the `bindings` property

In the component tag:
```
<child-component movie="$ctrl.parentMovie" />
```

In the component definition object:
```
angular.module('heroApp').component('childComponent', {
  templateUrl: 'childComponent.html',
  controller: ChildController,
  bindings: {
    childMovie: '=movie', 
  }
});
```

In the above example, the `childMovie` property in the child scope will be bound to the `parentMovie` property in the parent scope.   

Note: There is a shorthand syntax if the property name in the child scope matches the tag attribute:
```
bindings: {
    movie: '=', 
}
```

The `=` symbol is one of several prefixes that define the type of binding to establish between the child scope property and the parent scope property. The others are `<`, `@`, and `&`. [[Official docs here]](https://docs.angularjs.org/api/ng/service/$compile#-scope-)  

* `=` establishes a two way binding. Changing the property in the parent will result in change in the child, and vice versa.

* `<` establishes a one way binding, parent to child. Changing the property in the parent will result in change in the child, but changing the child property will not affect the parent property.

* `@` will assign to the child property the string value of the tag attribute. If the attribute contains an [expression](https://docs.angularjs.org/guide/expression), the child property updates whenever the expression evaluates to a different string. For example:
```
<child-component description="The movie title is {{$ctrl.movie.title}}" />
```
```
bindings: {
    description: '@', 
}
```
Here, the `description` property in the child scope will be the current value of the expression `"The movie title is {{$ctrl.movie.title}}"`, where `movie` is an object in the parent scope. 

* `&` is a bit tricky, and it seems there's no compelling reason to ever use it. It allows you to evaluate an expression  in the parent scope, substituting parameters with variables from the child scope. An example ([plunk](https://plnkr.co/edit/7wrbciuCAVumF6YUgeef?p=preview)):
```
<child-component 
  foo = "myVar + $ctrl.parentVar + myOtherVar"
</child-component>
``` 
``` 
angular.module('heroApp').component('childComponent', {
  template: "<div>{{  $ctrl.parentFoo({myVar:5, myOtherVar:'xyz'})  }}</div>",
  bindings: {
    parentFoo: '&foo'
  }
});
``` 
Given `parentVar=10`, the expression `parentFoo({myVar:5, myOtherVar:'xyz'})` will evaluate to `5 + 10 + 'xyz'` and the component will render as:
```
<div>15xyz</div>
```
> provides a way to execute an expression in the context of the parent scope. If no attr name is specified then the attribute name is assumed to be the same as the local name. Given `<my-component my-attr="count = count + value">` and the isolate scope definition `scope: { localFn:'&myAttr' }`, the isolate scope property `localFn` will point to a function wrapper for the `count = count + value` expression. Often it's desirable to pass data from the isolated scope via an expression to the parent scope. This can be done by passing a map of local variable names and values into the expression wrapper fn. For example, if the expression is `increment(amount)` then we can specify the amount value by calling the localFn as `localFn({amount: 22})`.  

`&` is often used to pass to the child scope a reference to a function in the parent scope. Then, the from the child scope the function is used as a callback to pass data back to the parent. In practice, however, the same effect can be achieved by using '<' to pass the function, which is more straightforward and avoids the awkward curly braces syntax to pass parameters (`{amount: 22}`). Consider:

Using `&`:

```
<child-component parent-foo="$ctrl.foo(bar)"/>
```
```
angular.module('heroApp').component('childComponent', {
  template: '<button ng-click="$ctrl.parentFoo({bar:'xyz'})">Call foo in parent</button>',
  controller: ChildController,
  bindings: {
    parentFoo: '&'
  }
});
```

The equivalent,using `<`:  
```
<child-component parent-foo="$ctrl.foo"/>
```
```
angular.module('heroApp').component('childComponent', {
  template: '<button ng-click="$ctrl.parentFoo('xyz')">Call foo in parent</button>',
  controller: ChildController,
  bindings: {
    parentFoo: '<'
  }
});
```

#### Hands on example

To see the different prefixes in action, open this [plunk](https://plnkr.co/edit/w0nVkNRABvsWLnMbt17U?p=preview).

#### One-time binding(initialization) using `::`  
[[Official docs]](https://docs.angularjs.org/guide/expression#one-time-binding)  
Later versions of AngularJS introduce the option to have a one-time binding, where the child scope property is updated only once. This improves performance by eliminating the need to watch the parent property. The syntax is different from above; to declare a one-time binding, you add `::` in front of the expression in the **component tag**:

```
<child-component 
  tagline = "::$ctrl.tagline">
</child-component>
```

This will propagate the value of `tagline` to the child scope without establishing a one-way or two-way binding. **Note**: if `tagline` is initially `undefined` in the parent scope, angular will watch it until it changes and then make a one-time update of the corresponding property in the child scope. 

### Summary

The table below shows how the prefixes work depending on whether the property is an object, array, string, etc.
![How the various isolate scope bindings work](https://i.imgur.com/xkjLxeC.jpg)

Note: The syntax for directives is a bit different than that for components. If dealing with legacy code or you need to use directives, see https://www.3pillarglobal.com/insights/angularjs-understanding-directive-scope for a discussion of prefixes in the context of directives.

#### Scope hierarchies
https://docs.angularjs.org/guide/scope#scope-hierarchies


#### Further resources:  
https://stackoverflow.com/a/13033249/9226401
