

# Screens
Screens are straightforward if using code exported from the editor simply copy and paste the code into a new class file.

To load a screen from json. You must use [this method](https://github.com/shadowmaster435/GooeyEditor/blob/9aec8c8ac26be5056dbef2f24a89dd2d48a567ef/src/main/java/org/shadowmaster435/gooeyeditor/screen/GuiScreen.java#L139), elements loaded this way must be manually obtained you can use [this method](https://github.com/shadowmaster435/GooeyEditor/blob/9aec8c8ac26be5056dbef2f24a89dd2d48a567ef/src/main/java/org/shadowmaster435/gooeyeditor/screen/GuiScreen.java#L59) to get elements by their name.

***
# Handled Screens

You may still use the exported code from the editor but you will need to extend `HandledGuiScreen` instead, you will also need to edit your init method.

## Slots
Slots, specifically slot widgets, slot grid widgets, and player inventory widgets. Must have their corresponding slots set manually, any slot assignment mentioned hereafter must be done in the clinit method. 

Slot grid widgets and player inventory widgets provide methods to easily assign slots. See below.

[Slot Grid](https://github.com/shadowmaster435/GooeyEditor/blob/9aec8c8ac26be5056dbef2f24a89dd2d48a567ef/src/main/java/org/shadowmaster435/gooeyeditor/screen/elements/SlotGridWidget.java#L83)

[Player Inventory](https://github.com/shadowmaster435/GooeyEditor/blob/9aec8c8ac26be5056dbef2f24a89dd2d48a567ef/src/main/java/org/shadowmaster435/gooeyeditor/screen/elements/PlayerInventoryWidget.java#L48)


For single slots simply set its "displayed slot" to the slot you want displayed.

***
# Screen Handlers
Used alongside handled screens the mod provides its own screen handler class which extends the vanilla one.

This class also provides automatic slot creation methods. ([see here](https://github.com/shadowmaster435/GooeyEditor/blob/9aec8c8ac26be5056dbef2f24a89dd2d48a567ef/src/main/java/org/shadowmaster435/gooeyeditor/screen/GuiScreenHandler.java#L40))

# Note
Any registration of screens or screen handlers is done the same as you would without this mod as is the instantiation of screens and screen handlers so if your confused consult a guide on vanilla screen handlers and screens.



