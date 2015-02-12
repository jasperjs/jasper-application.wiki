*Areas* allows you to separate your large javascript application into parts, that can be async loaded at runtime (see [[Packaging application]] for more details). Due package process, task split all javascript code into seperate js-files (one file per area).

Each area should represent single feature/functionality of the application.

To create new area type

``` shell
yo jasper:area <AREANAME>
```

For instance:

``` shell
yo jasper:area profiles
```

This command create an area in your `app` folder. In the project tree, area - is just a folder with `_area.json` configuration file. Area can contains different parts of jasper application: [[components]], [[decorators]], [[services]] etc. All components placed in this folder - mark as a part of this area.

## Area configuration

`_area.json` specifies some area properties:

``` json
{
  "name": "profiles",
  "dependencies": [ "core" ]
}
```

### name

**Type**: String

Specify area name. If undefined - area name is a parent folder name.

### dependencies
**Type**: String[]

Areas can have a relationship between other areas. This property specifies an array of other area names, which should be loaded before this area. 

For instance, if you are using `ServiceA` (from `AreaA`) as dependency of `ServiceB` (from `AreaB`) - you need to mark dependencies as `[ "AreaA" ]` of `AreaB` in `_area.json` configuration file, because to create ServiceB instance Jasper need to ensure, that AreaA (with ServiceA) allready loaded.

Specify empty array if your area has no depedencies of other areas.

### scripts

**Type**: String[]
**Default value**: []

Array of additional scripts, which must be included to the area

### bootstrap

**Type**: Boolean
**Default value**: false

Specify that area's scripts and template must be placed to bootstrap script (_base.min.js) during [[packaging  process|Packaging application]]

## Areas in application

TODO