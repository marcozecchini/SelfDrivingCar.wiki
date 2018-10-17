Right after the end of *setup()*, *loop()* is called. As the name suggested, it starts looping infinitely. It, essentially, stores the ultrasonic sensor measurements; if the car is in automatic drive, sets properly the speed; with the received value of the LDR sensor, sets the led as high or low; it sends the message through Xbee and, finally, it waits a little to start again.

```C
void loop() {
  distanceFront = get_distance(trigger_front, echo_front);
  distanceLeft = get_distance(trigger_left, echo_left);

  if(automatic){
    if(distanceFront<frontLimit) //If I am too close
      set_speed(255, distanceFront*2);
    else if(distanceLeft>=35) //If I am too far from the wall I need to go closer
      set_speed(255-distanceLeft+25, 255); // go to the left, decrease left, left right
    else if(distanceLeft<13) //If I am too close to the wall I need to go farther
      set_speed(255, 125); //go to the right, decrease right, increase left
    else
      set_speed(200,200);
  }

  //measurement of ldr sensor
  
  #ifdef WITHOUT_REGISTER
  ldr_value = analogRead(ldr_sensor);
  
  if (ldr_value < 80)
      digitalWrite(led, HIGH);
  else
      digitalWrite(led, LOW);
      
  #else
  
    if (ldr_value < 80)
      PORTD = PORTD | (1<<P_led);
  else
      PORTD = PORTD &~(1<<P_led);
      
  #endif
  sendMessage(ldr_value);
    
  delay(500);
}
```
Let's now examine more deeply the functions called by *loop()*.

## get_distance
This function has the role of computing the distance among the ultrasonic sensor and an object. In order to do so, a first very short impulse is sent, setting to HIGH the trigger pin, waiting few microseconds and setting to LOW the trigger pin, and, then, using *pulseIn* we count how long it takes for the signal to come back to the echo pin. Finally, computing properly it is possible to turn the duration into distance in cm.
![](https://electrosome.com/wp-content/uploads/2014/08/Working-of-HC-SR04-Ultrasonic-Sensor.jpg) 
```C
unsigned int get_distance(int trigger, int echo){
  unsigned long duration;
  //clean the trigger pin
  digitalWrite(trigger, LOW);
  delayMicroseconds(2);
  //send the impulse
  digitalWrite(trigger, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigger, LOW);
  duration = pulseIn(echo, HIGH);
  return duration * 0.034/2;
}
```

## set_speed
This function has the simple task of setting using two *AnalogWrite* functions the speed of the motor using a number in this range `[0, 255]` 

## Measurement of ldr sensor
Two ways are implemented to collect the LDR sensor value: the first calls `AnalogRead` and the seconds uses the AVR approach. 
It might be checked that we have set the `ADIE` pin to '1' enabling interrupts when ADC read occurs; it follows that if we want to store the value we need to handle this interrupt. It is done by this function: once called it store `ADC` value into ldr_value.
```C
ISR(ADC_vect)  // include the name of the interrupt vector
{
    ldr_value = ADC;          // in this case 10 bits are being used but only needs to read the high value for 8 bit precision
}
```

## sendMessage
Last function involved is *sendMessage* that has the role of sending the data through the serial interface. Having properly set, as we explained in [Hardware](https://github.com/marcozecchini/SelfDrivingCar/wiki/Hardware) section, this bytes will be forwarded to the Xbee antenna that sends them.
```C
void sendMessage(int value){
  long sum = 0; // Accumulate the checksum

  // API frame Start Delimiter
  USART_transmit(frameStartByte);
  
  // RF Data
  USART_transmit((value >> 8) & 0xFF);  // ADC temperature reading (high byte)
  USART_transmit(value & 0xFF);  // ADC temperature reading (low byte)
  sum += ((value >> 8) & 0xFF)+(value & 0xFF); 

    // RF Data 1 (Left sensor)
  int dleft=int(distanceLeft);
  USART_transmit((dleft >> 8) & 0xFF);  // left distance reading (high byte)
  USART_transmit(dleft & 0xFF);  // left distance reading (low byte)
  sum += ((dleft >> 8) & 0xFF)+(dleft & 0xFF);
   
  // RF Data 2 (Front sensor)
  int dfront=int(distanceFront);
  USART_transmit((dfront >> 8) & 0xFF);  // left distance reading (high byte)
  USART_transmit(dfront & 0xFF);  // left distance reading (low byte)
  sum += ((dfront >> 8) & 0xFF)+(dfront & 0xFF); 
  
  // Checksum = 0xFF - the 8 bit sum of bytes from offset 3 (Frame Type) to this byte.
  USART_transmit( 0xFF - ( sum & 0xFF));

  // Pause to let the microcontroller settle down if needed
  delay(50);  
}
```
Let' s take a look of how the message is formatted. After having initialized a variable that will take care of the message checksum, a "start" byte is sent. Follow, the high byte of the LDR measurement, the low byte of it, the high byte of left distance sensor, and so on as the snippet code above shows. Last byte sent is calculated from `0xFF - (sum & 0xFF)` that will constitute the checksum byte.

## towardsFront and towardsBack
These function are twin functions that set motors to go front or go back: this is simply done setting as HIGH or LOW properly the pins.
```C
void towardsFront(){
  #ifdef WITHOUT_REGISTER
  digitalWrite(left_motor_1, HIGH);
  digitalWrite(left_motor_2, LOW);
  digitalWrite(right_motor_1, HIGH);
  digitalWrite(right_motor_2, LOW);
  #else
  PORTD = 1<<P_left_motor_enable_pin | 1<<P_left_motor_1 | 0<<P_left_motor_2;
  PORTB = 1<<P_right_motor_enable_pin | 1<<P_right_motor_1 | 0<<P_right_motor_2;
  #endif
}
```
