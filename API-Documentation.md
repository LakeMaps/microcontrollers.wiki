This page is intended as a reference for the developers of the communication protocol that will enable our interfacing microcontrollers to speak to our computers (both onboard and shoreside).

It describes the message structure to be followed and defines an exhaustive set of commands that are used to communicate between devices. Further, each command has an inherent payload structure for each direction of data transfer which is also described here.

Development of this page is being discussed in [this issue](https://github.com/LakeMaps/Arduino/issues/1).

## Table of Contents

1. [Protocol Syntax](https://github.com/LakeMaps/Arduino/wiki/Protocol-Syntax)
   * [Message Structure](https://github.com/LakeMaps/Arduino/wiki/Protocol-Syntax#message-structure)
   * [Start Indicator Byte](https://github.com/LakeMaps/Arduino/wiki/Protocol-Syntax#start-indicator-byte)
   * [Command Number Byte](https://github.com/LakeMaps/Arduino/wiki/Protocol-Syntax#command-number-byte)
   * [Payload](https://github.com/LakeMaps/Arduino/wiki/Protocol-Syntax#payload)
   * [CRC-16 Checksum](https://github.com/LakeMaps/Arduino/wiki/Protocol-Syntax#crc16--checksum)

2. [Wireless Communication Commands](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API)
    * [`0x00` - Reset Wireless Module](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API#command-0x00--reset-wireless-module)
    * [`0x01` - Set Wireless Configuration](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API#command-0x01--set-wireless-module-configuration)
    * [`0x02` - Get Wireless Configuration](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API#command-0x02--get-wireless-module-configuration)
    * [`0x03` - Wireless Receive](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API#command-0x03--wireless-receive)
    * [`0x04` - Wireless Transmit](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API#command-0x04--wireless-transmit)

3. [Propulsion Module Commands](https://github.com/LakeMaps/Arduino/wiki/Propulsion-Microcontroller-API)
    * [`0x10` - Reset Propulsion Module](https://github.com/LakeMaps/Arduino/wiki/Propulsion-Microcontroller-API#command-0x10--reset-motor-controller)
    * [`0x11` - Set Propulsion Configuration](https://github.com/LakeMaps/Arduino/wiki/Propulsion-Microcontroller-API#command-0x11--set-motor-controller-configuration)
    * [`0x12` - Get Propulsion Configuration](https://github.com/LakeMaps/Arduino/wiki/Propulsion-Microcontroller-API#command-0x12--get-motor-controller-configuration)
    * [`0x13` - Set Motor Speeds](https://github.com/LakeMaps/Arduino/wiki/Propulsion-Microcontroller-API#command-0x13--set-motor-speeds)