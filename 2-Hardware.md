## Hardware Setup

### Pikon telescope
Telescope from 3D printed parts and Pipe. See here: [https://pikonic.com/](https://pikonic.com/)

### Dobson mount
Easy to build telescope mount from special plywood (Siebdruckplatte) - not documented yet.

### Raspberry Pi Camera module
We use V1.3. No experience with V2.0 yet.

### Raspberry Pi
We use Model 3 with Raspian but older ones should work too.
The Raspi runs sends the motion data ([G-code](https://en.wikipedia.org/wiki/G-code)) via USB to an Arduino with GRBL Firmware: [https://github.com/gnea/grbl](https://github.com/gnea/grbl).

### Arduino
The Arduino Uno receives movement commands via USB/serial connection. The installed firmware GRBL translates this directly into stepper movement signals and keeps track of accerlation, speed, position, limits and much more.
Its powered with 5V via USB. 

### GRBL CNC Shield V3
The shield sits on top of the Arduino. It houses the stepper motor drivers.
It arranges the I/O pins from the Arduino for more appropriate connections for stepper drivers and the steppers itself, configuration jumpers end stops (if used) and power supply. 
It contains no electronic parts except capacitors for the motor drivers.

### Power supply
We use a 12V 2A powersupply to power the stepper motors and drivers. 12-36V is suitable. This is connected to the GRBL CNC shield.
5V and 2-3A are needed for the Raspberry Pi. Usually its powered via USB.
For later mobile use a 12V battery and a step down converter can be used.

### DRV8825 stepper motor
We use one for each axis. The Arduino sends direction and step signals and the driverchip gives voltage to the 2 steppermotor coils (to say it simple).
There are jumper pins (M0/M1/M2) for each driver on the CNC shield. This sets the amount of microsteps. We bridged all of them to divide a full step (1,8 degree) into 32 microsteps to get a better resolution and smoother movement of the telescope.
There is a little potentiometer on each driver board. The voltage between ground and the potentiometer must be the half of the desired motor current. We put it on 0,5V for a motor current of 1A. (The CNC-board must be connected to the used voltage input)

### Stepper motor
We use 17HS4401S standard steppers. (Nema 17, 200 steps per revolution = 1,8°, rated for 1,5A)
For the first try we have a 1:3 timing belt drive on 3D printed holders.

### USB Gamepad
Any cheap USB gamepad should work. Ours has 8 buttons and the steering cross.

### Other options
There is a Raspberry Pi CNC Hat, which is basicly the same as our setup (GRBL-Arduino + CNC-shield + motordrivers). Costs around 50€

[https://wiki.protoneer.co.nz/Raspberry_Pi_CNC](https://wiki.protoneer.co.nz/Raspberry_Pi_CNC)

Here a list of other possible controllboards (usually with different firmware then GRBL).

[https://reprap.org/wiki/List_of_electronics](https://reprap.org/wiki/List_of_electronics)

These are usually faster then the Arduino Uno (means the steppers can also reach higher speeds) and have extras we actually don't need for a telescope control. 

### Worth to try
There is the PyCNC and the less complex raspigcd project:
* [https://github.com/pantadeusz/raspigcd](https://github.com/pantadeusz/raspigcd)
* [https://github.com/Nikolay-Kha/PyCNC](https://github.com/Nikolay-Kha/PyCNC)

both should run directly on the Raspberry and send the signals to the stepper drivers, keeping track of position and accerlation. No Arduino etc. needed.
Seems suitable for easy linear 2-axis movement.