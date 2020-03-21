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

The initialiser for this class calls the initialiser of `lib.app.App()` - this handles some of the basic setup for the app. Functions from this superclass can then be used to more easily display the required contents on the screen. See the technical documentation for more information.
