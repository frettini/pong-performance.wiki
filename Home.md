# Welcome to the pong-performance wiki!

Here I will give more details on how the unity application works and the format and addresses of the OSC messages.

There are streams of data in both direction, from Unity to ext and ext to Unity.
Since the program is intended to be used by two performers, there are two transmitters which target different IP addresses.
There is also one receiver which retrieves all the incoming messages.

## Transmission addresses (Unity to external): 
For the transmission, the addresses are the same regardless of which side of the pong game you are on. The only thing that defines the side is the **IP address**

Here is a list of the addresses used:
* ball position on x axis (float: approx...): /ball/pos/x
* ball hit the top border (bang): /ball/hit/top
* ball hit the bottom border (bang): /ball/hit/bottom
* point won (bang): /point/win
* point lost (bang): /point/lose
* paddle position on y axis (float: approx -3.6 to 3.6)  : /paddle/pos/y
* paddle hits the ball (bang): /paddle/hit/ball

## Receiving addresses (external to Unity):
To send a message to unity, the address seperates left to right for paddle operations and are singular for ball operations.

* control speed of ball (float : from 0.0 to 1.0) : /ball/speed
* control left paddle pos x (float : from 0.0 to 1.0) : /paddle/left/pos/y
* control right paddle pos x (float : from 0.0 to 1.0) : /paddle/right/pos/y
* control general slow motion (float : from 0.0 to 1.0) : /scene/slowmo
* control ball trail effect (float : from 0.0 to 1.0) : /ball/trail/length
* control general glitch effects (float : from 0.0 to 1.0) : /glitch/intensity ; /glitch/flip ; /glitch/color