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


