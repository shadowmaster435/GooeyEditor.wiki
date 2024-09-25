This guide will provide examples on how to implement this for your mod as well as create your own elements.

As a general rule of thumb this guide is meant to explain the basics. 

It is recommended you check out classes yourself if you plan to make your own elements as most included widgets have javadocs. Though any important pieces of code are linked in this guide.

To add this to your project

create a folder in your project root called "libs"

download the mod and put it in this folder

put this in your build.gradle repositories
```
    flatDir {
            dirs "./libs"
    }
```

And this in your dependancies
```
    modImplementation 'org.shadowmaster435:GooeyEditor-VERSION'
```

[Element Creation](https://github.com/shadowmaster435/GooeyEditor/wiki/Element-Creation)

[Implementation](https://github.com/shadowmaster435/GooeyEditor/wiki/Implementation)

# Editor Controls

* Undo: Crtl + Z
* Redo: Crtl + Shift + Z
* Prevent Resizing: (Hold) Left Alt

