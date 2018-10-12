Arduino libreries are often just wrappers around libc functions or rewrites of functions libc already provides. Serial communications is one good example. Arduino provides you with its own implementation of ```Serial.print()```, ```Serial.println()``` and ```Serial.read()``` methods.

## USART_init()
The first instruction that ```setup()``` executes is calling ```USART_init()``` which initializes the serial communication, both for sending data through the USB interface and for sending data to the Xbee device that will send data to the associated device.
```C
#define BAUD_RATE 9600
#define BAUD_RATE_DIVISOR (F_CPU / 16 / BAUD_RATE - 1)

void USART_init(void) {
  UCSR0A = 0 << TXC0 | 0 << U2X0 | 0 << MPCM0; 
  UCSR0B = 1 << RXCIE0 | 0 << TXCIE0 | 0 << UDRIE0 | 1 << RXEN0 | 1 << TXEN0 | 0 << UCSZ02 | 0 << TXB80; 
  UCSR0C = 0 << UMSEL01 | 0 << UMSEL00 | 0 << UPM01 | 0 << UPM00 | 0 << USBS0 | 1 << UCSZ01 | 1 << UCSZ00 | 1 << UCPOL0; 

  //Baud Rate initialization
  UBRR0 = BAUD_RATE_DIVISOR;
}
```
AVR microcontrollers have three control and status registers. Register ```UCSR0A``` mostly contains status data. ```UCSR0B``` and ```UCSR0C``` contain all the configuration settings. See the tables in the end of article for all possible values.

AVR Libc provides helper macros for baud rate calculations. Header file requires F_CPU and BAUD to be defined. This then fills the ```UBBR``` register

```UCSZ20```, ```UCSZ01``` and ```UCSZ00``` control the data size. Possible sizes are 5-bit (000), 6-bit (001), 7-bit (010), 8-bit (011) and 9-bit (111). Most common used data size is 8-bit.

The device is configured in this way:
* No Double Speed (```U2X0```), Multi-processor Communication Mode disabled (```MPCM0```)
* Interrupts receiver enabled (```RXCIE0```), transmitter disabled (```TXCIE0```), 8 bit character size.
* Asynchronous operation, no parity, 1 stop bit, 8 bit character size
