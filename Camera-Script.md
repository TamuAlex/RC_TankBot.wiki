For the moment, the camera script only works on a local network, but there is an option to have it working over the internet.

## Local network
For transmitting the images on a local network, the motion library is used.

Once the motion command is executed, the camera feed starts being streamed on port 8080.


## Internet
Although not implemented, there is a way to stream the video feed over the internet.

In the .... script, there is a ffmpeg command to start streaming to an ip with the RTMP protocol. Then, in a server with Nginx, this feed is recieved, but, for the moment, there is no way to connect this RTMP stream to a unity project.