### Usage of this Page
This page contains the commands used when communicating to and from the Navigation Module.

More details about the communication protocol can be found via the [API Documentation Homepage](https://github.com/LakeMaps/Arduino/wiki/API-Documentation).

---

## Command 0x20 – Reset Navigation Module

**Request Message:**
* Payload Size: 1 byte (null)

**Response Message:**
* Payload Size: 1 byte

---

## Command 0x21 - Set Configuration

---

## Command 0x22 - Get Configuration

---

## Command 0x23 - Get NMEA Sentence

* Details on NMEA 0183 Sentences can be found [here](http://www.gpsinformation.org/dale/nmea.htm).

**Request Message:**
* Payload Size: 1 byte (null)

**Response Message:**
* Payload Size: 80 bytes

Byte|	Description|	Valid Range
|:---:|:---:|:---:|
0-3|Age of Data (ms)|unsigned long (4 bytes)
4-79|NMEA Sentence|ASCII String

---

## Command 0x24 - Get Compact GPS Data

**Request Message:**
* Payload Size: 1 byte (null)

**Response Message:**
* Payload Size: 30 bytes

Byte|	Description|	Valid Range
|:---:|:---:|:---:|
0 to 3|Latitude|float (4 bytes)
4 to 7|Longitude|float 4 bytes)
8 to 11|Altitude (m)|float (4 bytes)
12 to 15|Course|float (4 bytes)
16 to 19|Speed (m/s)|float (4 bytes)
20 to 21|Satellites|unsigned short (2 bytes)
22 to 25|HDOP (in 1/100ths)|unsigned long (4 bytes)
26 to 29|Age of Data (ms)|unsigned long (4 bytes)

---

## Command 0x25 - Get Detailed GPS Accuracy

**Request Message:**
* Payload Size: 1 byte (null)

**Response Message:**
* Payload Size: 25 bytes

Byte|	Description|	Valid Range
|:---:|:---:|:---:|
0|Fix Type|1=None, 2=2D, 3=3D
1 to 12|Satellite PRNs| 0-255 (each byte)
13 to 16|PDOP|unsigned long (4 bytes)
17 to 20|HDOP|unsigned long (4 bytes)
21 to 24|VDOP|unsigned long (4 bytes)

---

## Command 0x2F - Error Reply

**Request Message:**
* Not applicable. A general error message is sent when a request has not been understood by the module (such as a CRC16 failure) or some other error occurred preventing a normal reply to a message.

**Response Message:**
* Payload Size: 1 bytes

Value|	Description|
|:---:|:---:|
0x01|CRC Error
0x02|No Valid Data Available


INCOMPLETE: https://github.com/sparkfun/SparkFun_MMA8452Q_Arduino_Library/tree/V_1.1.0
