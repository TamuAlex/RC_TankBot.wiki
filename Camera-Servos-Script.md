In this section, the servos scripts for the camera are explained.

There are three scripts related to the movement of the robot: 
* [servoCameraDeclaration](https://github.com/TamuAlex/RC_TankBot/blob/main/RaspCode/Servos/servoCameraDeclaration.py)
* [servoCamera](https://github.com/TamuAlex/RC_TankBot/blob/main/RaspCode/Servos/servocamera.py)
* [servoCameraScript](https://github.com/TamuAlex/RC_TankBot/blob/main/RaspCode/Servos/servoCameraScript.py)

## servoCameraDeclaration
This scripts initialize the servos' pins, initializing them as PWM.

Furthermore, it also implements a get ad a set function to interact with the servos' pulsewidth.

It includes more functions related to the speed of the motors, but they are not used.


## servoCamera
This script contains a class named servoCameraMovement, that implement all the possible movements the servos can make:
* Up
* Down
* Stop

It uses the servoCameraDeclaration script to communicate with the pins, so, in the case the pins are changed, only this script needs to be edited.


## servoCameraScript
This Script instantiate a "servoCameraMovement" object from the servoCameraMovement class in the servoCamera script, and implements the communication with the AMQP queue. For further information on how this communication works, see .....

This scripts receives a message with the name of the function the movement object has to execute, and creates a new thread for moving the servo. The multithreading programming is for allowing the script to move more than one servo at a time.