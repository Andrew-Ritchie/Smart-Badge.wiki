## Install esptools
This is needed to flash the device with the microPython firmware.

Follow the installation instructions [here](https://docs.micropython.org/en/latest/esp32/tutorial/intro.html#esp32-intro) to install `esptools`.

If you are running on Linux you may need to change your permissions to access the USB ports.

## Using REPL
To use the REPL (interactive shell) follow the instructions [here](https://docs.micropython.org/en/latest/esp8266/tutorial/repl.html)

### Mac
For Mac, identify the serial port being used and run the following to open an interactive shell:

```
screen /dev/tty.usbserial-XXXX 115200 –L

```

For Mojave OS install the following.

```
https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
```

Once installed use the following command.

```
screen /dev/tty.SLAB_USBtoUART 115200 –L
```

## Installing `ampy`
This tool allows easily accessing the ESP32 filesystem.

```
pip install adafruit-ampy
```

Requires fix: https://github.com/scientifichackers/ampy/issues/19