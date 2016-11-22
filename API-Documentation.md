### Usage of this Page
This page is intended for the developers of the communication protocol that will enable our interfacing microcontrollers to speak to our computers (both onboard and shoreside).

It describes the message structure to be followed and defines an exhaustive set of commands that are used to communicate between devices. Further, each command has an inherent payload structure for each direction of data transfer which is also described here.

Development of this page is being discussed in [this issue](https://github.com/LakeMaps/Arduino/issues/1).

### Table of Contents
1.  [Protocol Syntax](https://github.com/LakeMaps/Arduino/wiki/API-Documentation#protocol-syntax)
   * [Message Structure](https://github.com/LakeMaps/Arduino/wiki/API-Documentation#message-structure)
   * [Start Indicator Byte](https://github.com/LakeMaps/Arduino/wiki/API-Documentation#start-indicator)
   * [Command Number](https://github.com/LakeMaps/Arduino/wiki/API-Documentation#command-number)
   * [Payload](https://github.com/LakeMaps/Arduino/wiki/API-Documentation#payload)
   * [CRC-16 Checksum](https://github.com/LakeMaps/Arduino/wiki/API-Documentation#crc16--checksum)
2.  [Wireless Communication Commands](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API)
   * [0x00 - Reset Wireless Module](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API#command-0x00--reset-wireless-module)
   * [0x01 - Set Wireless Configuration](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API#command-0x01--set-wireless-module-configuration)
   * [0x02 - Get Wireless Configuration](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API#command-0x02--get-wireless-module-configuration)
   * [0x03 - Wireless Receive](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API#command-0x03--wireless-receive)
   * [0x04 - Wireless Transmit](https://github.com/LakeMaps/Arduino/wiki/Wireless-Communication-Microcontroller-API#command-0x04--wireless-transmit)
3.  [Propulsion Module Commands](https://github.com/LakeMaps/Arduino/wiki/Propulsion-Microcontroller-API)
   * [0x10 - Reset Propulsion Module](https://github.com/LakeMaps/Arduino/wiki/Propulsion-Microcontroller-API#command-0x10--reset-motor-controller)
   * [0x11 - Set Propulsion Configuration](https://github.com/LakeMaps/Arduino/wiki/Propulsion-Microcontroller-API#command-0x11--set-motor-controller-configuration)
   * [0x12 - Get Propulsion Configuration](https://github.com/LakeMaps/Arduino/wiki/Propulsion-Microcontroller-API#command-0x12--get-motor-controller-configuration)
   * [0x13 - Set Motor Speeds](https://github.com/LakeMaps/Arduino/wiki/Propulsion-Microcontroller-API#command-0x13--set-motor-speeds)

## Protocol Syntax
The protocol is used to provide a consistent method by which serial communication is sent/received on the boat. It begins and ends with a standard header and footer and contains a payload of varying size dependent upon the function of the message (command) being sent.

The protocol assumes the computer (onboard or shoreside) is issuing a request to the microcontroller. In this way, the computer is able to control the flow and rate of information transfer.
The structure of a message is as follows:
### Message Structure
| Start Indicator| Command Number| Payload | CRC16 (MSB) | CRC16 (LSB) |
| :-------------: |:-------------:| :-----:| :-----:| :-----:|
| 0xAA | 0x00 to 0xFF | Varying Size | 0x00 to 0xFF | 0x00 to 0xFF |

### Start Indicator Byte
Each message begins with the same byte, always 0xAA.

### Command Number
The type of message being sent is indicated by the command number. Each microcontroller has a block of commands reserved exclusively for it. This provides further consistency and a means of easily adding commands.

Block Start	|Block End|	Microcontroller|
| :-------------: |:-------------:| :-----:|
0x00|	0x0F|	Wireless Communications|
0x10|	0x1F|	Propulsion
0x20|	0x2F|	Navigation
0x30|	0x3F|	
0x40|	0x4F|	
0x50|	0x5F|	
0x60|	0x6F|	
0x70|	0x7F|	
0x80|	0x8F|	
0x90|	0x9F|	
0xA0|	0xAF|	
0xB0|	0xBF|	
0xC0|	0xCF|	
0xD0|	0xDF|	
0xE0|	0xEF|	
0xF0|	0xFF|	

### Payload
The payload of each message is dependent upon the command issued. However, each command has a specific payload length associated with both the request and the response message.

### CRC16 – Checksum
The CRC16 (a 16-bit [Cyclic Redundancy Check](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)) is a method by which the validity of a serial message can be verified. It is a mathematical equation applied to the entire message (except the CRC itself) by the sender and is then verified by the receiver. If there is a discrepancy then it is known that the message is corrupted.