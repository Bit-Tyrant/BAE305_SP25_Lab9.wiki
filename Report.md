# Lab  9. Take Control: The PID Feedback Controller
***

By: Zachary Lloyd, Andrew Meade, Z Uruakpa 

***
## Summary
***

&nbsp; Building upon the robot car developed in previous labs, this experiment implements a PID (Proportional-Integral-Derivative) control system to regulate the robot’s distance from a wall. Using a preloaded Arduino PID library, the system adjusts motor output based on ultrasonic sensor feedback. The primary objective is to tune the PID coefficients (Kp, Ki, Kd) to minimize error and maintain a stable, accurate positioning in relation to a wall.

***
## Materials
***

•	SparkFun Inventor’s kit

&nbsp;&nbsp;  o 	RedBoard

&nbsp;&nbsp;  o 	Ultrasonic sensor

&nbsp;&nbsp;  o 	Two motors

&nbsp;&nbsp;  o 	Motor Driver

&nbsp;&nbsp;  o 	Battery pack


***
## Assembly Procedures
***

&nbsp; The robot car and the interface code for it were built over the course of the past few labs. They remain in the same condition as before, with some modifications to the code after the inclusion of the 'PID_V2' Library, by Brett Beauregard. These conditions will be described in the *Test Procedure and Results* section.

***
## Test Equipment
***

1.) A computer running Arduino IDE and Chrome Browser

***
## Test Procedure and Results
***

&nbsp; The testing procedure was reconciling code to work with the imported library. There weren't many sweeping changes to the original code besides connecting the library to the existing code. We initialized variables that would allow it to take distance sensing data and use a PID function to calibrate the speed of the motors. We set the output of the PID, affected by the coefficients: Kp, Ki, and Kd, to be the output of the machine responding to sensing a wall, trying to correct to keep the car at a set distance.

&nbsp; Once the program could recognize the PID function and respond to the wall, fine tuning it required a careful eye. Each member of the team made an effort to isolate the correct coefficients. Through trial and error we isolated the coefficients that we felt gave us the best outcome and demonstrated it to Dr. Jarro. Below is our code from Lab 6 updated to control for distance using a PID control.

```cpp


#include <PID_v2.h>  
const int trigPin = 6;  
const int echoPin = 7;

float duration, distance;
double setpoint = 10;                

double measurement;                   

double output;                        

double check;                         

double Kp = 8;                       

double Ki = 1.2 ;                      

double Kd = 0.25;                      

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String Distance;
String speed;
PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd Direction );
void setup() {  

  myPID.SetTunings(Kp, Ki, Kd);                         

  myPID.SetMode(AUTOMATIC);         

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  pinMode(trigPin, OUTPUT);  
	pinMode(echoPin, INPUT); 
  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
 
}  
void loop() {  
myPID.Compute();                                          

speed = (map(output, 0, 255, 70, 255));
	 digitalWrite(trigPin, LOW);  
	delayMicroseconds(2);  
	digitalWrite(trigPin, HIGH);  
	delayMicroseconds(10);  
	digitalWrite(trigPin, LOW); 
duration = pulseIn(echoPin, HIGH); 
distance = (duration*.0343)/2; 
Serial.print("Distance: ");  
	Serial.println(distance);  
	delay(1000);  
  Serial.print(setpoint);                                   

  Serial.print(measurement);                                

  Serial.print(output);   

if (distance<10)
{
rightMotor(0);
leftMotor(0);
}
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      Distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
      int speed=Distance.toInt();


      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speed);

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(-speed);                                //drive the right wheel forward
        leftMotor(speed);                                 //drive the left wheel forward
                                 //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(speed);                               //drive the right wheel forward
        leftMotor(-speed);                                //drive the left wheel forward
                                          //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(speed);                               //drive the right wheel forward
        leftMotor(speed);                                 //drive the left wheel forward
                                          //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(-speed);                                //drive the right wheel forward
        leftMotor(-speed);                                //drive the left wheel forward
       ;                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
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
```
***
## Discussion
***

&nbsp; Adapting the values of Kp, Ki, and Kd was more difficult than finding the answer or calculation. It was not coding skill that decided how it worked, it was by observation. It was reminiscent of the first PID program, the grain feeder, by observation. Feedback is intuitive to the human brain but seeing how these mathematical operations effected the feedback and tuning the coefficients to see what would be the most stable long term was interesting. It makes sense how this would be an important part of using automation to maintain any longer term process you wanted to engineer.

***
## Conclusion
***

&nbsp; The lab was about integrating a PID controller into the existing code for the robot car. The PID code itself was granted via a library, but needed to be connected into existing code. Finally then, tuning the Kp, Ki, and Kd variables to have the desired reaction in maintaining distance from the wall. We adjusted the variable values based on a rough idea of what we were looking for, something that would respond to the wall, but not make a jerking motion. This jerking motion doesn't necessarily have a precise definition in our case, something of a sudden momentary acceleration and deceleration. We used our own internal version of PID to adjust the variables, going small and going big on each variable until it was a simple and smooth backwards and forwards motion. We used the help of Dr. Jarro to produce the desired result of what he expected to see in the system, and were approved for it.