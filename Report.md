# Lab  9. Take Control: The PID Feedback Controller
***

By: Zachary Lloyd, Andrew Meade, Z Uruakpa 

***
## Summary
***

&nbsp; Using the robot car built and coded in the last few labs, the intent of this lab is to create a program with PID control to maintain a set distance from a wall. Using variables as coefficients for a pre-loaded library, the objective is to tune the algorithm to adjust based on the sensor information and to keep a set distance from the wall.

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


***
## Discussion
***


***
## Conclusion
***

&nbsp; The lab was about integrating a PID controller into the existing code for the robot car. The PID code itself was granted via a library, but needed to be connected into existing code. Finally then, tuning the Kp, Ki, and Kd variables to have the desired reaction in maintaining distance from the wall. We adjusted the variable values based on a rough idea of what we were looking for, something that would respond to the wall, but not make a jerking motion. This jerking motion doesn't necessarily have a precise definition in our case, something of a sudden momentary acceleration and deceleration. We used our own internal version of PID to adjust the variables, going small and going big on each variable until it was a simple and smooth backwards and forwards motion. We used the help of Dr. Jarro to produce the desired result of what he expected to see in the system, and were approved for it.