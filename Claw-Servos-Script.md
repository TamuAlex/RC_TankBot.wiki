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
This Script instantiate a "servoArmMovement" object from the servoArmMovement class in the servoArm script, and implements the communication with the AMQP queue. For further information on how this communication works, see .....

This scripts receives a message with the name of the function the movement object has to execute, and creates a new thread for moving the servo. The multithreading programming is for allowing the script to move more than one servo at a time.