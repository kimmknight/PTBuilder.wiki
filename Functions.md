### **addDevice**(deviceName, deviceModel, x, y)

Adds a device to the logical workspace.

Example:

`addDevice("R1","2911",100,100)`

### **addModule**(deviceName, slot, model)

Adds a module to a device.

Examples:

`addModule("R1","0/0","HWIC-1GE-SFP")`

`addModule("R1","0/0/0","GLC-TE")`

### **addLink**(device1Name, device1Interface, device2Name, device2Interface, linkType)

Create a link between two devices.

Example:

`addLink("R1","GigabitEthernet0/0","S1","GigabitEthernet0/1", "straight")`

### **configurePcIp**(deviceName, [dhcpEnabled], [ipaddress], [subnetMask], [defaultGateway], [dnsServer])

Configures the IP address settings on a PC or Server.

`configurePcIp("PC1", false, "192.168.0.10", "255.255.255.0", "192.168.0.1")`

### **configureIosDevice**(deviceName, commands)

Sends configuration commands to a Cisco IOS device.

`configureIosDevice("R2", "hostname R1\ninterface GigabitEthernet0/1\nno shutdown")`