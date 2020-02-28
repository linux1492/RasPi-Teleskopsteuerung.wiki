### Raspberry Pi
OS is Raspbian buster.
Python 3 is used to
* Read the inputs from Joypad/keyboard (using PyGame)
* send the desired movement with G-code to the Arduino - command reference: [https://github.com/gnea/grbl/wiki/Grbl-v1.1-Jogging](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Jogging)
* runs raspistill to capture pictures
* read the messages from the GRBL-Arduino
* somehow to show the videostream/preview of the telescope camera

A future plan is to run the Raspberry headless and send data bi-directional to a remote laptop.
For the video stream we aim for low latency.
An extra display/monitor and keyboard can also be used but may be unhandy outdoors. 

### Arduino
The Arduino is flashed with the GRBL Firmware 1.1: [https://github.com/gnea/grbl](https://github.com/gnea/grbl)
Thats easy and worked out of the box.

Another firmware could be OnStep: [https://github.com/hjd1964/OnStep](https://github.com/hjd1964/OnStep)
Depending on which type is used maybe the easier way. 
Its especially designed for DIY telescope mounts and brings already all thinkable features (including the common LX200 protocol for interacting with astronomy software)

Both are well documented with an very active community around.

### Other trys
Using just the Raspberry with the [Adafruit stepper HAT](https://www.adafruit.com/product/2348) didnt work well.
There is no motor current adjustment and due to Raspian is no real time operating system its very complicated to manage the right timings, set acceleration and keep track of the exact position.