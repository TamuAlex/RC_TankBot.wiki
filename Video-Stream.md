The camera streaming is implemented using the [rtsp-simple-server](https://github.com/aler9/rtsp-simple-server).
<br>
The video streaming is controlled by the [streaming.py script](https://github.com/TamuAlex/RC_TankBot/blob/main/RaspCode/CameraStream/streaming.py). It tarts listening to a WebScoket server, and once it gets the instruction to start emiting the video, the script starts the rtsp-simple-server.

<br>

For further information, read [this section of the readme](https://github.com/TamuAlex/RC_TankBot/blob/main/README.md#connecting-to-the-robot)

<br>

## Types of messages accepted
This script accepts the messages that starts with an "s", and it has two different messages:
* **s'start' ->** start the streaming
* **s'stop' ->** stops the streaming
