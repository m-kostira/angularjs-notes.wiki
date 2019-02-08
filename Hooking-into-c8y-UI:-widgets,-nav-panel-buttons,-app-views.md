http://resources.cumulocity.com/documentation/jssdk/latest/

#### c8yNavigator  
Service to modify the menu (left nav panel);  
Add new menu entries, Remove navigation entries from the menu
![](https://github.com/m-kostira/angularjs-notes/blob/master/img/c8yNavigator.png)

#### c8y-dashboard-gridstack 
component that provides attribute default-children which can be used to add children to the dashboard programmatically
![](https://github.com/m-kostira/angularjs-notes/blob/master/img/dashboard-gridstack.png)

Default widgets object need to provide a position, name, title and can also provide a configuration which is provided to the widget 
![](https://github.com/m-kostira/angularjs-notes/blob/master/img/default-widgets.png)


### action bar
This is a horizontal bar that stays fixed at the top, below the [main header bar](http://styleguide.cumulocity.com/components/main-header-bar)

http://styleguide.cumulocity.com/components/action-bar/#  
http://resources.cumulocity.com/documentation/jssdk/latest/#/api/c8y.ui.directive:c8yUiActionBarSet  
objects can be added from anywhere in the markup,  just wrap them in  <c8y-ui-action-bar-set>
``` 
    <c8y-ui-action-bar-set>
        <a href="" action-bar-position="left" ng-click="doSomething()">
            Edit
        </a>
        <a href="" ng-click="doSomething()">
            Remove
        </a>
    </c8y-ui-action-bar-set>

```
### Modal

http://resources.cumulocity.com/documentation/jssdk/latest/#/api/c8y.ui.service:c8yModal
http://angular-ui.github.io/bootstrap/#!#modal

```
 function popupAddIODDModal() {
      return c8yModal({ component: 'a5nAddIODDModal' })
        .then(addIODD)
        .then(() => c8yAlert.success(gettextCatalog.getString('IODD added.')));
    }


```

```

```

