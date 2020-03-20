This page explains how a simple app can be added setup for the SmartBadge, using the example of MainMenuApp

To setup a new app, create a Python file corresponding to the app to be created (e.g. `main_menu.py`) in the root directory.

Before creating the application itself, the following lines are necessary:

```
import lvgl as lv
from lib.screen.display import Display
from lib.ext.sensors import Buttons
from machine import Timer

# Initialise LittlevGL
lv.init()

# Initialise communication with the ILI9341 display
display = Display() # Note that lib.screen.display may need to be modified depending on SPI connections used for the display

buttons = Buttons(up=27, down=33, left=25,
                  right=12, a=35, b=26, x=34, y=32) # These can be changed depending on the pins chosen

tim = Timer(-1) # A timer is often useful in applications
MainMenuApp(disp, buttons, tim) # This can be replaced with the app you create below
```

Create a class for the app which uses the App class defined in `lib.app` (e.g. `class MainMenuApp(lib.app.App)`). 

The initialiser for this class calls the initialiser of `lib.app.App()` - this handles some of the basic setup for the app. Functions from this superclass can then be used to more easily display the required contents on the screen. See below for these functions, and example usage.

### `lib.app`

This handles some of the LittlevGL overhead to make the process of creating applications a bit more streamlined for users

 #### `App`
> ##### `App(self, name, display, buttons, timer, **kwargs)`
> Constructs a new app.
>> `name` - A string to identify the application 
>> `display` - The ILI9341 display device object as created in the above example
>> `buttons` - The peripheral buttons to be used for the device
>> `timer` - A simple timer which is often useful for applications
>> `**kwargs` - Pass button callbacks using this as shown for the MainMenuApp example 

> ##### `App.set_title(self, title, font_size=None)`
> Display a title at the top of the app screen
>> `title` - The string to display
>> `font_size` - Specify as 28 to have larger text, or don't specify for default size
 

> ##### `App.add_item(self, name, item, selectable=False)`
> Add a widget to the screen
>> `name` - A string to identify the widget
>> `item` - The widget object. This can be one of the many widgets pre-included in `lib.ext.screen.widgets` or custom created using LittlevGL documentation. More details about widgets can be found in ____
>> `selectable` - Set this to be true if the widget should be able to be clicked 

> ##### `App.get_cont(self)`
> Return the container widget for further customisation of app

> ##### `App.load_screen(self)`
> Call this after creating the application to display it on the device

> ##### `App.set_buttons(self, btn_left, btn_right, btn_up, btn_down, btn_a, btn_b, btn_x, btn_y)`
> Used internally in the initialiser to specify callbacks for each of the buttons if provided
