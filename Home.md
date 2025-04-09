# BAE305-SP25-Lab9
Leah and Brynn's Lab 9 Report
# Laboratory Report for Lab 9 of BAE305 Spring 2024
# Lab 9 – PID Feedback Controller
* By: Leah Moylan and Brynn Cooper
* Date Submitted: April 9th, 2025

# Summary

The goal of this lab is to learn how to use an ultrasonic distance module as a sensor and implement a PID controller on an Arduino. We modified the code to implement a PID and measured distance while the robot moved. Our outcome was that with PID code and the function _error = measurement - setpoint_, the robot is able to move based on distance to an object.

# Materials

1. Red Board
2. Ultrasonic sensor
3. 2 Motors
4. Motor Driver
5. Battery Pack
6. Circuit Configuration from Lab 8
7. Computer running Arduino IDE and Chrome Browser

# Methods / Tests

**Part 1 - PID Use**

1. We first opened Arduino IDE and installed "PID_V2" Version 2.0.1 By Brett Beauregard in the Library Manager search.

2. Next, we used the Lab 8 Code. In our results, we outlined how we took this code and modified it to implement a PID control. The original code modified by Carlos Jarro is given below:

```c++
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.

  Modified by:
  Carlos Jarro for University of Kentucky's BAE305 Lab 6
  02/28/2024
*/
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int trigPin = 6;        //trigger pin for distance snesor
const int echoPin = 7;        //echo pin for distance sensor
//const int RED = 5;
//const int GREEN = 4;


String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String motorSpeedStr;

int motorSpeed;               //speed integer for the motors
float duration, distance;     //duration and distance for the distance sensor

int counter = 0;

/********************************************************************************/
void setup()
{
  mySerial.begin(9600);       //Default Baud Rate for software serial communications

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  
  //set the distance sensor trigger pin as output and the echo pin as input
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);


 // pinMode(RED,OUTPUT);
  //pinMode(GREEN,OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer
  //prompt the user to enter a command
  Serial.println("Enter a direction followed by speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left, s = stop");
  Serial.println("Example command: f 50 or s 0");
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*340/10000)/2; // Units are cm
  counter = counter + 1;
  if (counter%200 == 0) 
  {
    mySerial.print("Distance: ");
    mySerial.println(distance);
    Serial.print("Distance: ");
    Serial.println(distance);
    delayMicroseconds(100);
  }

  if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
  {
    botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
    motorSpeedStr = Serial.readStringUntil('\n');           //read the characters in the command until you reach the second space
    motorSpeed = motorSpeedStr.toInt();
    Serial.print(botDirection);
    Serial.print(" ");
    Serial.println(motorSpeedStr);
  }

  recvWithEndMarker();
  if (newData == true)
  {
    strcpy(tempChars, receivedChars);
    parseData();
    botDirection = botDir;
    motorSpeed = botSpeed;
    newData = false;
    Serial.println(botDirection);
    Serial.println(motorSpeed);
  }

  if (distance > 10)
  {                                                     //if the switch is in the ON position
    if (botDirection == "f")                         //if the entered direction is forward
    {
      rightMotor(motorSpeed);                                //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "b")                    //if the entered direction is backward
    {
      rightMotor(-motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "r")                     //if the entered direction is right
    {
      rightMotor(-motorSpeed);                               //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "l")                   //if the entered direction is left
    {
      rightMotor(motorSpeed);                                //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "s")
    {
      rightMotor(0);
      leftMotor(0);
//      digitalWrite(GREEN,LOW);
//      digitalWrite(RED,HIGH);
    }
  }
  else if (distance < 10)
  {
    if (botDirection == "b")
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
    }
    else
    {
      Serial.print("Object Detected at ");
      Serial.print(distance);
      Serial.println(" cm");
      rightMotor(0);                                  //turn the right motor off
      leftMotor(0);                                   //turn the left motor off
    }
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, " "); // this continues where the previous call left off
    //strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    botSpeed = atoi(strtokIndx);     // Use this line for sending sepeed as an integer

}
```
**Part 2 - Keep Your Distance**

1. The code that we used for section 2.1 is given below. This is the code that includes the modifications outlined in Part 1 of this lab. The modified code for part 2 is outlined in the test results. The code is below:

```c++
#include <SoftwareSerial.h>
#include <PID_v2.h>

// Define PID control variables
double setpoint = 0.0;   // Desired value
double measurement = 0.0; // Current sensor reading
double output = 0.0;      // PID controller output

// Define PID tuning parameters
double Kp = 1.0;  // Proportional gain
double Ki = 0.0;  // Integral gain
double Kd = 0.0;  // Derivative gain

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int trigPin = 6;        //trigger pin for distance snesor
const int echoPin = 7;        //echo pin for distance sensor
//const int RED = 5;
//const int GREEN = 4;

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String motorSpeedStr;

int motorSpeed;               //speed integer for the motors
float duration, distance;     //duration and distance for the distance sensor

int counter = 0;

/********************************************************************************/
void setup()
{
  myPID.SetTunings(Kp, Ki, Kd);
  myPID.SetMode(AUTOMATIC);

  mySerial.begin(9600);       //Default Baud Rate for software serial communications

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  
  //set the distance sensor trigger pin as output and the echo pin as input
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  // pinMode(RED,OUTPUT);
  // pinMode(GREEN,OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer
  //prompt the user to enter a command
  Serial.println("Enter a direction followed by speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left, s = stop");
  Serial.println("Example command: f 50 or s 0");
}

/********************************************************************************/
void loop()
{
  Serial.print("Setpoint: " + String(setpoint));
  Serial.print(" Measurement: " + String(measurement));
  Serial.println(" Output: " + String(output));
//  Serial.println("Kp: " + String(Kp));
//  Serial.p
rintln("Ki: " + String(Ki));
//  Serial.println("Kd: " + String(Kd));
//  Serial.println(); // Adds an extra blank line for spacing
    
  measurement = distance;
  
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*340/10000)/2; // Units are cm
  counter = counter + 1;

  myPID.Compute();

  if (counter%200 == 0) 
  {
    mySerial.print("Distance: ");
    mySerial.println(distance);
    Serial.print("Distance: ");
    Serial.println(distance);
    delayMicroseconds(100);
  }

  if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
  {
    botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
    motorSpeedStr = Serial.readStringUntil('\n');           //read the characters in the command until you reach the second space
    motorSpeed = motorSpeedStr.toInt();
    Serial.print(botDirection);
    Serial.print(" ");
    Serial.println(motorSpeedStr);
  }

  recvWithEndMarker();
  if (newData == true)
  {
    strcpy(tempChars, receivedChars);
    parseData();
    botDirection = botDir;
    motorSpeed = botSpeed;
    newData = false;
    Serial.println(botDirection);
    Serial.println(motorSpeed);
  }

  if (distance > 10)
  {                                                     //if the switch is in the ON position
    if (botDirection == "f")                         //if the entered direction is forward
    {
      rightMotor(-motorSpeed);                                //drive the right wheel forward
      leftMotor(-motorSpeed);                                 //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "b")                    //if the entered direction is backward
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(motorSpeed);                                //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "r")                     //if the entered direction is right
    {
      rightMotor(-motorSpeed);                               //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "l")                   //if the entered direction is left
    {
      rightMotor(motorSpeed);                                //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "s")
    {
      rightMotor(0);
      leftMotor(0);
//      digitalWrite(GREEN,LOW);
//      digitalWrite(RED,HIGH);
    }
  }
  else if (distance < 10)
  {
    if (botDirection == "b")
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
    }
    else
    {
      Serial.print("Object Detected at ");
      Serial.print(distance);
      Serial.println(" cm");
      rightMotor(0);                                  //turn the right motor off
      leftMotor(0);                                   //turn the left motor off
    }
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, " "); // this continues where the previous call left off
    //strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    botSpeed = atoi(strtokIndx);     // Use this line for sending sepeed as an integer

}
```

# Test Results

1. The modified code for step 1.1 of this lab are shown below. First, we included the PID library and defined all of the variables. This is located at the beginning of the code.

```c++
#include <SoftwareSerial.h>
#include <PID_v2.h>

// Define PID control variables
double setpoint = 0.0;   // Desired value
double measurement = 0.0; // Current sensor reading
double output = 0.0;      // PID controller output

// Define PID tuning parameters
double Kp = 1.0;  // Proportional gain
double Ki = 0.0;  // Integral gain
double Kd = 0.0;  // Derivative gain

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);
```
We then initialized the PID by setting the mode and tunings. This code is located beneath the void setup.

```c++
void setup()
{
  myPID.SetTunings(Kp, Ki, Kd);
  myPID.SetMode(AUTOMATIC);
```
Then, within the loop function, we added code to run the PID, and added code to write the values to the serial port to verify that it works. Note that we made sure the variable measurement was equal to distance away from the robot.
```c++
void loop()
{
  Serial.print("Setpoint: " + String(setpoint));
  Serial.print(" Measurement: " + String(measurement));
  Serial.println(" Output: " + String(output));
//  Serial.println("Kp: " + String(Kp));
//  Serial.p
rintln("Ki: " + String(Ki));
//  Serial.println("Kd: " + String(Kd));
//  Serial.println(); // Adds an extra blank line for spacing
    
  measurement = distance;

  myPID.Compute();
```
**Part 2 - Keep Your Distance**

1. The modified code for section 2.1 is given below. This code is to make the robot move forward or backward depending on the measured distance.

The first thing we did with the code is to initialize an error variable to zero.

```c++
double error = 0;
```
The next thing we added was a void moveBasedOnDistance variable. This code includes an if else statement to where the motorSpeed would move forward, but if an obstacle was detected it would start moving backward. If the robot was unsure, then the motor would stop. The modified code is given below:

```c++
void moveBasedOnDistance() {
  setpoint = 35;
  error = measurement - setpoint;
  motorSpeed = (map(output, 0, 100, 100, 255)) ;
    if (error > 0) { 
        // Safe to move forward
        rightMotor(-motorSpeed);
        leftMotor(-motorSpeed);
        Serial.println("Moving Forward");
    } 
    else if (error < 0) {  
        // Obstacle detected, move backward
        Serial.println("Obstacle detected! Moving Backward.");
        rightMotor(motorSpeed);
        leftMotor(motorSpeed);
        delay(1000); // Move backward for a short time
        rightMotor(0);
        leftMotor(0);
    } 
    else {
        // Stop if unsure
        Serial.println("Stopping");
        rightMotor(0);
        leftMotor(0);
    }
}
```
Note that we wrote a function indicating whether the robot would move forward or back. This function is Error = setpoint - measurement. When the error < 0 it would move backward, but when error > 0 it would move forward. 

# Discussion
The main design decision we had to make in this lab was defining the tuning parameters: Kp (proportional gain), Ki (integral gain), and Kd (derivative gain). We tested out different values for each parameter and observed how the robot responded. When our proportional gain gain was too high, our robot responded too quickly and overshot the correct distance. When our integral gain was too low, our robot never got to the distance setpoint because the accumulated error wasn't being eliminated. Our first test value for derivative gain was 1 which ended up being about right. After testing multiple Kp and Ki values we landed on Kp = 0.5 and Ki = 0.5. These values allowed the robot to correct its errors without overshooting too much and too quickly. A different combination of tuning parameters may have worked just as well, but these are the ones we found the most success with. Additionally, we found it helpful to restart the robot after we made design changes so that we weren't starting off each test with accumulated error.

# Conclusion
In this lab, we created a PID control to keep our robot from previous labs at a set distance from the wall. We added a PID control library to our robot code and fine tuned the parameters to keep the overshoot of the error correction as small as possible so the robot remained as close to the set distance as possible. The most important results were determining which Kp, Ki, and Kd values to use. This helped us to understand how the PID control equation works and how error, setpoint, and overshoot relate to each other.
