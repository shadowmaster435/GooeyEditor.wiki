Sample code

    private boolean method = false;
    
    public boolean field = false;
    
    @Override
    public Property[] getProperties() {

        var field_property = new Property("Field Example", "field", "field", Boolean.class);
        var method_property = new Property("Method Example", "setMethod", "getMethod", Boolean.class);

        return new Property[]{field_property, method_property};
    }
    
    public void setMethod(boolean value) {
        method = value;
    }
    
    public boolean getMethod() {
        return method;
    }

test