Overview on how to create and register elements.




***

### Properties.

To add properties for an element to the editor you must create and register properties.

To create a property you must provide what you want the name to display as in the editor a field or setter and getter method for a private field and one of the available property types


Available property types are
* `Boolean.class`
* `Integer.class`
* `Double.class`
* `Float.class`
* `String.class`
* `Identifier.class`
* `Vector(2-4)(f,d,i).class`(all of joml's vector classes)

To register any created properties you must use (and optionally override) the `getProperties` method though keep in mind there will always be base properties for any created element ([see here](https://github.com/shadowmaster435/GooeyEditor/blob/9aec8c8ac26be5056dbef2f24a89dd2d48a567ef/src/main/java/org/shadowmaster435/gooeyeditor/screen/elements/SealedGuiElement.java#L696))

To register a field as a property it MUST be public or else an error will be thrown.

If registering a private field or extra functionality is desired one may register a getter and setter method.


`

Example
```

private boolean method = false;

public int field = 0;

@Override
public Property[] getProperties() {

   
    var field_property = new Property("Field Example", "field", "field", Integer.class);
    
    var method_property = new Property("Method Example", "setMethod", "getMethod", Boolean.class);

    return new Property[]{field_property, method_property};
}

public void setMethod(boolean value) {
    method = value;
}

public boolean getMethod() {
    return method;
}
```

If extending a class you may want to keep properties registered in that class in this one. One may do so using the merge properties method.
```
@Override
public Property[] getProperties() {
    return mergeProperties(super.getProperties(), someProperty, ...);
}

```

