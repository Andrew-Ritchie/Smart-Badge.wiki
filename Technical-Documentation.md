This page documents the software on the SmartBadge.

## Structure
File structure

## Modules
<!-- --------------------------------------------- Bluetooth -->
<details>
<summary><b>Bluetooth</b></summary>

 ### `lib.ext.bt.btcomms`

 The Bluetooth classes on the SmartBadge use the UART service type, so any device broadcasting on Bluetooth as UART is, in theory, compatible.

 #### `BlueCommMaster`
> ##### `BlueCommMaster()`
> Constructs a master Bluetooth node.

> ##### `BlueCommMaster.connect(addr_type, addr)`
> Connect to a discovered device. Takes the result of the `detected_devices()` method as its input.

> ##### `BlueCommMaster.detected_devices()`
> Returns a list of all the detected devices as a list of tuples containing the address type and the address. This call waits until the last scan operation has completed.

> ##### `BlueCommMaster.irq(fn)`
> Registers the function `fn` as the interrupt callback for when the device receives data.

> ##### `BlueCommMaster.scan()`
> Starts the scanning process to find available devices.

> ##### `BlueCommMaster.send(data)`
> Sends `data` to the connected slave.

 #### `BlueCommSlave`
 > ##### `BlueCommSlave()`
 > Constructs a slave Bluetooth node.

 > ##### `BlueCommMaster.irq(fn)`
 > Registers the function `fn` as the interrupt callback for when the device receives data.

 > ##### `BlueCommMaster.send(data)`
 > Sends `data` to the connected master.
</details>

<!-- --------------------------------------------- Example -->
<details>
<summary><b>Example</b></summary>

 ### `path.to.module`

 Optional overview of the module.

 #### `ClassInModule`
> ##### `ClassInModule()`
> Description for constructor

> ##### `ClassInModule.method(argument)`
> Description for method of constructor

</details>
