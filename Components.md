https://docs.angularjs.org/guide/component
https://docs.angularjs.org/guide/component#example-of-a-component-tree  

A component binds a controller and a template and has isolate scope:
>'In order to make the definition easier, components enforce best practices like 
use of controllerAs, bindToController. They always have isolate scope and are
restricted to elements.'
    
bindToController - binds scope properties directly to the controller. E.g. if the component's html element has an attribute foo=10, angular will create a property on the controller foo with a value 10. 
    
controllerAs - the scope property name that the controller will be assigned to, defaults to $ctrl. I.e., you can use $ctrl in the template to reference the controller 

***

#### Passing data in and out of the controller 

Passing Objects:

Parent template:
```
<tr ng-repeat="mo in vm.managedObjects">
  <td><managed-object managedObject="mo" /></td>
</tr>

```

Component template:
```
<div>
    Managed Object id: {{vm.managedObject.id}}
</div>

```

***

Passing Strings:

Use @ in the bindings and {{}} in the templates. 

TODO examples
