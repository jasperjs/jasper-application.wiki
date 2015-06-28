#bind-to syntax

**This is an experimental api.**

Attribute `#bind-to` applied to the component's element allows you to retreive component instance in the host component.

For instance your application has two components: `parent-cmp` and `child-cmp`

``` typescript
class ParentCmp {
    
}
class ChildCmp {
    someAction(){
        // do stuff
    }
}
```

Template of the ParentCmp contains ChildCmp instance:

parent-cmp.html:

``` html
<p>Parent-cmp:</p>
<child-cmp></child-cmp>
```

In some cases you need to get a ChildCmp instance in the ParentCmp. You can do it by using `#bind-to` attribute on the child-cmp element:

parent-cmp.html:

``` html
<p>Parent-cmp:</p>
<child-cmp #bind-to="vm.childCmp"></child-cmp>
```

Then you can use it in ParentCmp:

``` typescript
class ParentCmp {
    childCmp: ChildCmp;

    delegate(){
        if(this.childCmp){
            this.childCmp.someAction();
        }
    }
}

```


