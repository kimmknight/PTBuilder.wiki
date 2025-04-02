### addDevice
_( deviceName, deviceModel, x, y )_

Adds a device to the logical workspace.

- *deviceModel* should be a string from [this list of models](https://github.com/kimmknight/PTBuilder/wiki/Device-Models)

Example:

`addDevice("R1","2911",100,100)`

### addModule
_( deviceName, slot, model )_

Adds a module to a device.

- _slot_ should be a string, typically be something like 0/0, 2/0, or 0/0/1
- _model_ should be a string from [this list of module models](https://github.com/kimmknight/PTBuilder/wiki/Module-Models)

Examples:

`addModule("R1","0/0","HWIC-1GE-SFP")`

`addModule("R1","0/0/0","GLC-TE")`

### addLink
_( device1Name, device1Interface, device2Name, device2Interface, linkType )_

Creates a link between two devices.

- _linkType_ should be a string from [this list of supported link types](https://github.com/kimmknight/PTBuilder/wiki/Link-Types)

Example:

`addLink("R1","GigabitEthernet0/0","S1","GigabitEthernet0/1", "straight")`

### configureIosDevice
_( deviceName, commands )_

Sends configuration commands to a Cisco IOS device.

Example:

`configureIosDevice("R2", "hostname R1\ninterface GigabitEthernet0/1\nno shutdown")`

### configurePcIp
_( deviceName, [dhcpEnabled], [ipAddress], [subnetMask], [defaultGateway], [dnsServer] )_

Configures the IP address settings on a PC or Server.

- All parameters except _deviceName_ are optional, however, if an _ipAddress_ is specified, a _subnetMask_ should also be specified

Example:

`configurePcIp("PC1", false, "192.168.0.10", "255.255.255.0", "192.168.0.1")`

### getDevices
_( [filter], [startsWith] )_

Returns the names of devices in the current network as an array of strings.

- _filter_ optionally specifies the type(s) of device you want returned
- _filter_ can be specified as a string, a number (ID), an array of strings, or an array of numbers
- If _filter_ is not specified, _all_ devices will be returned
- Device type can be specified from [this list of device types](https://github.com/kimmknight/PTBuilder/wiki/Device-Types)
- _startsWith_ optionally specifies a string that the device name must start with
  - For example: Return devices from _HQ_ by specifying "HQ-" (only works if devices are named accordingly)

Examples:

`getDevices("router")`

`getDevices(0)`

`getDevices(["switch", "router", "multilayerswitch"])`

`getDevices([0, 1, 16])`

`getDevices("switch", "HQ-")`

```
for (var device of getDevices(["router","switch","multilayerswitch"])) {
    configureIosDevice(device, "enable secret class");
}
```