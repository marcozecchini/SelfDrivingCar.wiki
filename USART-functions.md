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

## USART_trasmit
The following function is used to trasmit data through the UART interface. 
```C
void USART_transmit(char data)
{
  while((UCSR0A & (1<<UDRE0))==0x00); 
  UDR0 = data; //load data to UDR for transmission
}
```
First you have to make sure UART is ready to transmit new data. USART Data Register Empty `UDRE0`, which belongs to `UCSR0A` register, is set when the UDR0 register is empty and new data can be transmitted: so the code waits until this happen. Then, `UDR0`, the USART data register, register is filled with the data we want to transmit.

## USART_RX_vect
Reading data through the serial interface is made using an interrupt and then depending on the received character different actions are made (set the speed, change the direction of the vehicle, passing from automatic to manual and viceversa).

Once again the read works interacting with the USART data register, `UDR0`.
```C
ISR(USART_RX_vect) {
  char ch = UDR0; // read incoming byte to clear interrupt flag (ATmega328P datasheet, section 20.11)
  byte frametype = UDR0;
  if(!automatic)  
    {
      if ( ch == 'W')
      {      
        set_speed(255,255);     
      }   
      else if  ( ch == 'S')
      {        
        set_speed(0,0);     
      }
      else if  ( ch == 'A')
      {     
        set_speed(140,255);     
      }
      else if  ( ch == 'D')
      {     

        set_speed(255,140);     
      }
      else if( ch == 'B')
      {
        set_speed(0,0);
        if (!back)
        {
          back = true;
          towardsBack();
        }
        else
        {
          back = false;
          towardsFront();
        }
      }
      else if  ( ch == 'P')
      { 
        automatic=true;     
      }
     }
    else if  ( ch == 'O')
    { 
      automatic=false;   
      set_speed(0,0);   
    }
}
```

