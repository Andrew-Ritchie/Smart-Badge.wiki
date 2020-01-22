# Screen
### Micro-python demo
https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/display

To setup the ILI9341 display with the ESP32 make the following connections. These are the connections used to initialise the display in the code.

Connections:

| Display  |  ESP32           |
|----------|------------------|
| Vcc      |   Pin 14         |
| GND      |   GND            |
| CS       |   Pin 13         |
| RESET    |   Pin 4          |
| AO       |   Pin 12         |
| SDA      |   MOSI (Pin 18)  |
| SCK      |   SCK (Pin 19)   |
| LED      |   Pin 2          |

### Accelerometer
https://learn.adafruit.com/adafruit-lis3dh-triple-axis-accelerometer-breakout/python-circuitpython
_Uses circuit python but similar enough_