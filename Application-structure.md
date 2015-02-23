Jasper is a tiny framework that wraps AngularJS to provide component based principle for creating rich javascript applications.

Jasper hides from your application following depricated AngularJS api:

1. directive definition object
2. $scope
3. ng-controller, ng-include...
4. jqLite
5. modules

Main Jasper application components are

**Component** - custom HTML element, encapsulating own template and logic.

``` html
<my-button text="Press me" type="danger"></my-button>
```

[[Read more about components|Components]]

**Decorator component** - custom HTML attribute to add functionality to an existing HTML element. For instance it may be attribute that select text in 'input', when user focus the field:

``` html
<input type="text" select-on-focus />
```  

[[Read more about decorators|Decorators]]

**Service** - class, that encapsulates some app logic. For instance, service may make server remove API call, or do some calculations

[[Read more about services|Services]]

**Filter** - AngularJS filters. Common usage - formatting values in the templates. For instance formatting number as price:

``` html
<p>
  {{cart.total | price}}
</p>
```
[[Read more about filters|Filters]]

**Page** - represent an application page with own route and code-behind file. Page is a component. At the build time 'grunt-jasper' taks register page as component and route in JasperRouteProvider.

[[Read more about pages|Pages]]

**Area** - is a subset of the components above, which can be loaded asynchronously due runtime. Areas allows you to split large javascript-application into parts and load them on demand.

[[Read more about areas|Areas]]