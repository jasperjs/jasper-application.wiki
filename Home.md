Jasper is a tiny framework that wraps AngularJS to provide component based principle for creating rich javascript application.

Jasper hides from your application following depricated AngularJS api:

1. Directive definition object
2. $scope
3. Controllers
4. jqLite
5. modules

Main Jasper application components are

1. **Component** - custom HTML element, encapsulating own template and logic.

``` html
<my-button text="Press me" type="danger"></my-button>
```

[[Read more about components|Components]]

2. **Decorator component** - custom HTML attribute to add functionality to an existing HTML element. For instance it may be attribute that select 'input' value, when user setup focus:

``` html
<input type="text" select-on-focus />
```  

[[Read more about decorators|Decorators]]

3. **Service** - class, that encapsulates some app logic. For instance, service may make server remove API call, or do some calculations

[[Read more about services|Services]]

4. **Filter** - AngularJS filters. Common usage - formatting values in the templates. For instance formatting number as price:

``` html
<p>
  {{cart.total | price}}
</p>
```
[[Read more about filters|Filters]]

5. **Page** - represent an application page with own route and code-behind file. Page is a component. At the build time 'grunt-jasper' taks register page as component and route in JasperRouteProvider.

[[Read more about pages|Pages]]

6. **Area** - is a subset of your application, which can be loaded asynchronously due runtime. Areas allows you to aplit large javascript-application and load different parts on demand.