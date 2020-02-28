### Worth to try

There is the PyCNC and the less complex raspigcd project:
* [https://github.com/pantadeusz/raspigcd](https://github.com/pantadeusz/raspigcd)
* [https://github.com/Nikolay-Kha/PyCNC](https://github.com/Nikolay-Kha/PyCNC)

both should run directly on the Raspberry and send the signals to the stepper drivers, keeping track of position and accerlation. No Arduino etc. needed.
Seems suitable for easy linear 2-axis movement.

### Not successful
Using just the Raspberry with the [Adafruit stepper HAT](https://www.adafruit.com/product/2348) didnt work well.
There is no motor current adjustment and due to Raspian is no real time operating system its not trivial to manage the right timings, set acceleration and keep track of the exact position.
Same running the DRV8825 stepper motor driver directly on the RPi GPIO pins.

### OnStep
Another firmware could be OnStep: [https://github.com/hjd1964/OnStep](https://github.com/hjd1964/OnStep)
Depending on which type is used maybe the easier way. 
Its especially designed for DIY telescope mounts and brings already all thinkable features (including the common LX200 protocol for interacting with astronomy software)

Its like GRBL well documented with an very active community around.

### Raspberry Pi CNC Hat
There is a Raspberry Pi CNC Hat, which is basicly the same as our setup (GRBL-Arduino + CNC-shield + motordrivers). Costs around 50€

[https://wiki.protoneer.co.nz/Raspberry_Pi_CNC](https://wiki.protoneer.co.nz/Raspberry_Pi_CNC)

### List of other CNC/stepper controllers
(usually with different firmware then GRBL)

[https://reprap.org/wiki/List_of_electronics](https://reprap.org/wiki/List_of_electronics)

These are usually faster then the Arduino Uno (means the steppers can also reach higher speeds) and have many extras we actually don't need for an easy telescope control. 