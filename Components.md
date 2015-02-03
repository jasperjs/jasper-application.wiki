# Components

* [Overview](#user-content-overview) 
* [Structure of the component folder](#user-content-structure-of-the-component-folder) 
  * [Configuration](#user-content-configuration) 
    * [templateFile](#user-content-templatefile) 
    * [type](#user-content-type) 
    * [ctor](#user-content-ctor) 
    * [attributes](#user-content-attributes) 
  * [Code-behind](#user-content-code-behind) 
  * [Template](#user-content-template) 
  * [Stylesheets](#user-content-stylesheets) 

## Overview

*Component* - it's a reusable block of your application. Components allows you to extend html markup with your own HTML elements.

For instance your page markup may be following:

``` html
<order-list>
  <order-list-item for="item" ng-repeat="item in vm.items"></order-list-item>
</order-list>
```

`order-list` and `order-list-item` - is a *components*. When you want to extend your markup - you need to create component.

To create component type:

``` shell
yo jasper:component <AREANAME> <COMPONENT-TAG-NAME>
```

Where:

1. <AREANAME> - name of the area to which the component will belong;
2. <COMPONENT-TAG-NAME> - name of custom html tag for component.

For instance:

``` shell
yo jasper:component shop order-list
```

After that component will be created in `shop` area folder. When you are done run `grunt` to build application and you can use component as custom HTML tag: `<order-list></order-list>`

In application project component represents as folder

## Structure of the component folder

- `_definition.json` - file that store component configuration
- `component-name.html` - template for component
- 'ComponentName.ts` - typescript class with with component behaviour
- `component-name.css` - stylesheets for the component

Thus each component has all necessary to be reused in any part of your application.

### Configuration

Each component need to be configured. `_definition.json` contains a JSON configuration.

``` json
{
  "templateFile": "catalog-sets.html",
  "type": "component",
  "ctor": "app.shop.components.CatalogSets",
  "attributes": "category filters",

  /* other properties */
  
}
```

#### templateFile (required)

Each component must have a template file. The content of this template will rendered in component tag.

#### type (required)

Specifies a type of jasper application parts. For components it always `component`.

#### ctor

Specifies a contructor of the component's code-behind. If undefined - component will without logic (for encapsulating template only)

#### attributes

Specifies component external interface (works over [AngularJS isolate scope bindings](https://docs.angularjs.org/guide/directive)).

It's a space separated string, each word specify an attribute name of component. Value of each attribute binds to component's code-behind class instance.

There are three attribute binding:

1. Bind as expression result (angularjs '=' binding) - by default.
2. Bind as plain text (angularjs '@' binding). Specify `:text` after attribute name. For instance `attributes="heading:text"`.
3. Bind as expression (angularjs '&' binding).  Specify `:expr` after attribute name. Uses for creating component event model. For instance `attributes="on-click:expr"`.

All attributes will be binded to the component's code-behind as public properties.

### Code-behind

// TOOD

### Template

// TOOD

### Stylesheets

// TOOD