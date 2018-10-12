*setup()* is the first function called during the Arduino execution that, as the name suggests, has to perform the initial configuration of the board.

The instruction that setup() executes is calling *USART_init()* which initializes the serial communication, both for sending data through the USB interface and for sending data to the Xbee device that will send data to the associated device.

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