*setup()* is the first function called during the Arduino execution that, as the name suggests, has to perform the initial configuration of the board.

The instruction that setup() executes is calling *USART_init()* which initializes the serial communication, both for sending data through the USB interface and for sending data to the Xbee device that will send data to the associated device.

## Port initialization

As already explained in [Code Description](https://github.com/marcozecchini/SelfDrivingCar/wiki/Code-Description), the software is designed to work both with Arduino libraries and AVR commands and this also happens in this function:
```C
#ifdef WITHOUT_REGISTER
  //Initialize Front Sensor pins
  pinMode(echo_front, INPUT);
  pinMode(trigger_front, OUTPUT);
  //initialize Left sensor pins
  pinMode(echo_left, INPUT);
  pinMode(trigger_left, OUTPUT);
  
  //initialize left motor pins as output 
  pinMode(left_motor_enable_pin, OUTPUT);
  pinMode(left_motor_1, OUTPUT);
  pinMode(left_motor_2, OUTPUT);
  //turn on the left motor with the right direction
  digitalWrite(left_motor_enable_pin, HIGH);
  digitalWrite(left_motor_1, HIGH);
  digitalWrite(left_motor_2, LOW);

  //initialize l motor pins as output 
  pinMode(right_motor_enable_pin, OUTPUT);
  pinMode(right_motor_1, OUTPUT);
  pinMode(right_motor_2, OUTPUT);
  
  //turn on the right motor with the right direction
  digitalWrite(right_motor_enable_pin, HIGH);
  digitalWrite(right_motor_1, HIGH);
  digitalWrite(right_motor_2, LOW);
  
  // initialize led output connected to LDR
  pinMode(led, OUTPUT);
```
The purpose of this snippet of code is to initialize correctly the pins of Arduino either as output or as input (just the two linked to the echo pins of the ultrasonic sensors) and to "turn on" the two motors, also setting them going forwards.

The same thing is done using the AVR commands. Each port is controlled by three registers, which are also defined variables in the arduino language. The **DDR** register, determines whether the pin is an INPUT(0) or OUTPUT(1). The **PORT** register controls whether the pin is HIGH(1) or LOW(0), and the **PIN** register reads the state of INPUT pins set to input with pinMode(). The chips used on the Arduino UNO board (the ATmega328) have three ports:

* B (digital pin 8 to 13)
* C (analog input pins)
* D (digital pins 0 to 7)

It follows that the code above using AVR commands may be replicated as:

```C
  //initialize pins
  DDRD = 0<<D_echo_front | 1<<D_left_motor_enable_pin | 1<<D_left_motor_1 | 1<<D_left_motor_2 | 1<<D_led;
  DDRB = 1<<D_trigger_front | 0<<D_echo_left | 1<<D_trigger_left | 1<<D_right_motor_enable_pin | 1<<D_right_motor_1 | 1<<D_right_motor_2;

  //set properly the motors
  PORTD = 1<<P_left_motor_enable_pin | 1<<P_left_motor_1 | 0<<P_left_motor_2;
  PORTB = 1<<P_right_motor_enable_pin | 1<<P_right_motor_1 | 0<<P_right_motor_2;

```
## ADC initialization 

Last part of the code in the  *setup()* function implemented using AVR commands is that one that configures correctly the ADC interface. In order to do so some registers are used; we are going to see each of them:

The first one is ADMUX - ADC Multiplexer Selection Register - which is composed as follow.

![](http://www.krdcbd.com/mux-1.png)

* **Bits 7:6 – REFS1:0 – Reference Selection Bits** – These bits are used to choose the reference voltage. The combinations in the picture above are used. We are going to use the VCC (+5V) so the second option is set.

* **Bit 5 – ADLAR – ADC Left Adjust Result** – Make it ‘1’ to Left Adjust the ADC Result, adding to more bit for the conversion for a more accurate result. We set it as '0' because we don't need it.

* **Bits 3:0 – MUX3:0 – Analog Channel and Gain Selection Bits** are used to select the analog pins involved in our application. We will just select the pin *A0*.

The second register used is **ADCSRA – ADC Control and Status Register A** that has this bits:
![](https://i2.wp.com/maxembedded.com/wp-content/uploads/2011/06/adcsra.png?resize=1024%2C161)

* **Bit 7 – ADEN – ADC Enable** – As the name says, it enables the ADC feature. Unless this is enabled, ADC operations cannot take place across PORTC i.e. PORTC will behave as GPIO pins.
* **Bit 6 – ADSC – ADC Start Conversion** – Write this to ‘1’ before starting any conversion. This 1 is written as long as the conversion is in progress, after which it returns to zero. Normally it takes 13 ADC clock pulses for this operation. But when you call it for the first time, it takes 25 as it performs the initialization together with it.
* **Bit 5 – ADATE – ADC Auto Trigger Enable** – Setting it to ‘1’ enables auto-triggering of ADC. ADC is triggered automatically at every rising edge of clock pulse. View the SFIOR register for more details.
* **Bit 4 – ADIE – ADC Interrupt Enable** – Whenever a conversion is finished and the registers are updated, this bit is set to ‘1’ automatically. Thus, this is used to check whether the conversion is complete or not.
* **Bit 3 – ADIE – ADC Interrupt Enable** – When this bit is set to ‘1’, the ADC interrupt is enabled. This is used in the case of interrupt-driven ADC.
* **Bits 2:0 – ADPS2:0 – ADC Prescaler Select Bits** – The prescaler (division factor between XTAL frequency and the ADC clock frequency) is determined by selecting the proper combination from the following.
![](https://i1.wp.com/maxembedded.com/wp-content/uploads/2011/06/adc-prescaler-selections.png?w=780)

In conclusion, following this guidelines the board is set in this way.
```C
 ADMUX = 0<<REFS1 | 1<<REFS0 | 0<<ADLAR | 0<<MUX3 | 0<<MUX2 | 0<<MUX1 | 0<<MUX0;; // Voltage reference for ADC=AVCC (5.0V); configure ADLAR for right adjust for 10 bit resolution, select ADC0 (pin A0),
 ADCSRA = 1<<ADEN | 1<<ADSC | 1<<ADATE | 1<<ADIE | 1<<ADPS2 | 1<<ADPS1 | 1<<ADPS0;  // Enable ADC (ADEN), Start ADC conversion (ADSC) , Enable Auto Trigger, enable ADC Interrupts,  configure ADPS2-0 for 128 prescale ( frequency 16MHz/128=125kHz)
  
```