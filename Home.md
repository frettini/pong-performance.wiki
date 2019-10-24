# Welcome to the pong-performance wiki!

Here I will give more details on how the unity application works and the format and addresses of the OSC messages.

There are streams of data in both direction, from Unity to ext and ext to Unity.
Since the program is intended to be used by two performers, there are two transmitters which target different IP addresses.
There is also one receiver which retrieves all the incoming messages.

## Transmission addresses (Unity to external): 
For the transmission, the addresses are the same regardless of which side of the pong game you are on. The only thing that defines the side is the **IP address**

Here is a list of the addresses used:
* ball position on x axis    : /ball/pos/x
* ball hit the top border    : /ball/hit/top
* ball hit the bottom border : /ball/hit/bottom
* point won                  : /point/win
* point lost                 : /point/lose
* paddle position on y axis  : /paddle/pos/y
* paddle hits the ball       : /paddle/hit/ball


## Receiving addresses (external to Unity):
