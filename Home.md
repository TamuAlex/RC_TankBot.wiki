# RC_TankBot Wiki

This wiki explains how the project works, from the scripts to the networking connections, as well as the unity project.

## Scripts
In this section the raspberry scripts are explained.

Generally, there are three different scripts for each functionality (movement, claw servos, and camera servos). These are explained in the following sections, as long with the communication of the camera.


* [Movement](https://github.com/TamuAlex/RC_TankBot/wiki/Movement-Script)
* [Claw Servos](https://github.com/TamuAlex/RC_TankBot/wiki/Claw-Servos-Script)
* [Camera Servos](https://github.com/TamuAlex/RC_TankBot/wiki/Camera-Servos-Script)
* [Camera Stream](https://github.com/TamuAlex/RC_TankBot/wiki/Camera-Script)
## Networking Connections
The robot is connected to the network via WebSockets
It is connected to a server (Here is one [example](https://github.com/TamuAlex/RC_TankBot/blob/main/ServerMensaje.py) of how a server can be)

It would be better explained in the [Camera Stream](https://github.com/TamuAlex/RC_TankBot/wiki/Camera-Script) section

 
## Unity Project
A Unity project example can be found in the following link  (I works with AMQP, but the logic of the programming is the same)

[Unity Project](https://tuas365-my.sharepoint.com/:u:/g/personal/alejandro_ortegamartinez_edu_turkuamk_fi/EV5GIJV7zztJlzsSsNKfIsEBEG40_-QvP37fTVBgqF3KPA?e=YVPkDS)

(If there is any kind of problem with the link please contact alejandro.ormar@gmail.com)