# RC_TankBot Wiki

This wiki explains how the project works, from the scripts to the networking connections, as well as the unity project.

## Scripts
In this section the raspberry scripts are explained.

Generally, there are three different scripts for each functionality (movement, claw servos, and camera servos). These are explained in the following sections, as long with the communication of the camera.


* [Movement](https://github.com/TamuAlex/RC_TankBot/wiki/Movement-Script)
* [Claw Servos](https://github.com/TamuAlex/RC_TankBot/wiki/Claw-Servos-Script)
* [Camera Servos](https://github.com/TamuAlex/RC_TankBot/wiki/Camera-Servos-Script)
* [Camera Scripts](https://github.com/TamuAlex/RC_TankBot/wiki/Camera-Script)
## Networking Connections
The robot is connected to the Unity project via a AMQP queue, hosted in [CloudAMQP](https://www.cloudamqp.com/).

There are three diferent queues, one for each script (movement, clay servos, and camera servos). The scripts subscribe to each different queue, and start listening to them, while the Unity project publish different messages depending on the user input.

 
## Unity Project
The Unity project can be found in the following link:

[Unity Project](https://tuas365-my.sharepoint.com/:u:/g/personal/alejandro_ortegamartinez_edu_turkuamk_fi/EV5GIJV7zztJlzsSsNKfIsEBEG40_-QvP37fTVBgqF3KPA?e=YVPkDS)

(If there is any kind of problem with the link please contact alejandro.ormar@gmail.com)