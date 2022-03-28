In this section, the movement scripts are explained.

There are three scripts related to the movement of the robot: 
* [motors](https://github.com/TamuAlex/RC_TankBot/blob/main/RaspCode/motors/motors.py)
* [movement](https://github.com/TamuAlex/RC_TankBot/blob/main/RaspCode/motors/movement.py)
* [movementScript](https://github.com/TamuAlex/RC_TankBot/blob/main/RaspCode/motors/movementScript.py)

## Motors
This scripts initialize the motors' pins, initializing them as PWM.

Furthermore, it also implements functions to set the duty cycle of each motor, for making them move.

It includes more functions related to the speed of the motors, but they are not used.


## Movement
This script contains a class named movement, that implement all the possible movements the robot can make:
* Forward
* Backward
* Left
* Right
* Stop

It uses the Motors script to communicate with the pins, so, in the case the pins are changed, only the Motors movement needs to be edited.


## MovementScript
This Script instantiate a "movement" object from the movement class in the movement script, and implements the communication with the WebSocket.

This scripts receives a message with the name of the function the movement object has to execute, and use the attr command to execute it.

### Types of messages accepted
This scripts accepts messages starting with an m, and then, between quotes, the movement we want to perform:
* **m'forward' ->** Makes the robot move forward
* **m'back' ->** Makes the robot move backwards
* **m'left' ->** Makes the robot turn left
* **m'right' ->** Makes the robot turn right
* **m'stop' ->** Makes the robot stop