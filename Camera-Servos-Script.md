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

It uses the servoCameraDeclaration script to communicate with the pins, so, in the case the pins are changed, only that script needs to be edited.


## servoCameraScript
This Script instantiate a "ServoCamera" object from the servoCamera class in the movement script, and implements the communication with the WebSocket.

This scripts receives a message with the name of the function the movement object has to execute, and use the attr command to execute it.

### Types of messages accepted
This scripts accepts messages starting with an m, and then, between quotes, the movement we want to perform:
* **c'up' ->** Makes the camera look up
* **c'down' ->** Makes the camera look down
* **m'left' ->** Makes the camera look left
* **m'right' ->** Makes the camera look right

If an "s" is added to the type of movement, it causes that movement to stop:
* **c'sup' ->** Makes the camera stop looking up
* **c'sdown' ->** Makes the camera stop looking down
* **m'sleft' ->** Makes the camera stop looking left
* **m'sright' ->** Makes the camera stop looking right
