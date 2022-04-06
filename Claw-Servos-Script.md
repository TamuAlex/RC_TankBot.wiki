In this section, the servos scripts for the claw are explained.

There are three scripts related to the movement of the robot: 
* [servoArmDeclaration](https://github.com/TamuAlex/RC_TankBot/blob/main/RaspCode/Servos/servoArmDeclaration.py)
* [servoArm](https://github.com/TamuAlex/RC_TankBot/blob/main/RaspCode/Servos/servoArm.py)
* [servoArmScript](https://github.com/TamuAlex/RC_TankBot/blob/main/RaspCode/Servos/servoArmScript.py)

## servoArmDeclaration
This scripts initialize the servos' pins, initializing them as PWM.

Furthermore, it also implements a get ad a set function to interact with the servos' pulsewidth.

It includes more functions related to the speed of the motors, but they are not used.


## servoArm
This script contains a class named servoArmMovement, that implement all the possible movements the servos can make:
* Up
* Down
* Stop

It uses the servoArmDeclaration script to communicate with the pins, so, in the case the pins are changed, only this script needs to be edited.


## servoArmScript
This Script instantiate a "servoArm" object from the movement class in the servoArm script, and implements the communication with the WebSocket.

This scripts receives a message with the name of the function the movement object has to execute, and use the attr command to execute it.



### Types of messages accepted



This scripts accepts messages starting with an "a", and then, between quotes, the movement we want to perform:

The message has three parts:
* **The "a" parameter ->** Indicates that the message is intended for the arm script
<br>

* **The acronym of the movement ->** Indicates what kind of movement the servo has to do:
  + **u (up) ->** Makes the servo move up (The rotor servo moves to the left, and the claw servo opens)
  + **d (down) ->** Makes the servo move down (The rotor servo moves to the right, and the claw servo stops)
  + **s (stops) ->** Makes the servo stop
<br>

* **The acronym of the servo ->** Specifies which servo has to do the movement:
  + **S1 ->** The first servo, the one closest to the robot
  + **S2 ->** The second servo, the one furthest to the robot
  + **SR ->** The rotor servo, the one that makes the servo turn left and right
  + **SP ->** The claw servo
<br>
<br>

That way, we have the following possibilities:

* **a'[u,d,s]S1'->** To move up, down or to stop the first servo (servo arm closest to the robot).
* **a'[u,d,s]S2'->** To move up, down or to stop the second servo (second servo arm closest to the robot) .
* **a'[u,d,s]SR'->** To turn right (up) , left(down) or to stop the rotatory servo.  
* **a'[u,d,s]SP'->** To move open(up), close(down) or to stop the craw.