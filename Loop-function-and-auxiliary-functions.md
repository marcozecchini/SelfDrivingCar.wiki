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


