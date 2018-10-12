# Hardware

The hardware involed in this project is composed by the following components:
* Arduino Uno board
* Arduino Wireless Shield SD
* 2x Xbee S1
* 2x HC-SR04 Ultrasonic Sensor
* LDr sensor
* 2x server motor DC
* H-bridge (SN754410)
* Led 
* Resistors
* Wires

The following picture shows the connections that are made to ensure the process works.

![foto](https://github.com/marcozecchini/SelfDrivingCar/blob/master/Images/Circuit.png)

The whole system is mounted on a small structure with three wheels, two of them directly connected with the motors.

Note that the expansion board communicating with the Arduino board through the USART pins which are also used to communicate with a PC and the USB connector; a little switch at the top of the board enables either to use the serial interface to communicate with the Xbee or to communicate with the USB connector. Please check that the switch is in the right position depending of the needs.

![](https://store-cdn.arduino.cc/usa/catalog/product/cache/1/image/500x375/f8876a31b63532bbba4e781c30024a0a/a/0/a000065_iso.jpg)