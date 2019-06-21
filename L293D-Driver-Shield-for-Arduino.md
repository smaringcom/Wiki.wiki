L293D Driver shield for Arduino
***
### Introduction
Arduino is a good introduction to electronic production, by using the motor expansion board, it can be a good robot development platform. Here is a full-featured motor expansion board that drives a variety of simple to slightly more complex projects. This is a commonly used DC motor drive module, using the L293D chip small current DC motor drive chip. The pins are made to be compatible with Arduino and also facilitate enthusiasts to conduct the rapid Arduino-based development. 
![](https://ae01.alicdn.com/kf/HTB1pErRXfLsK1Rjy0Fbq6xSEXXau.jpg)
### Features
* 2pcs 5V server motor ports connected to Arduino's high-resolution high-precision timer - no jitter!
* 	Up to 4 bidirectional DC motors each with an 8-bit speed selection (approximately 0.5% resolution)
* 	Up to 2 stepper motors (unipolar or bipolar) single coil, dual coil, staggered or microstep.
* 	4 pcs H-Bridges: L293D chip provides .0.6A (peak 1.2A) current per bridge and is protected by thermal power off, 4.5V to 36V.
* 	The pull-down resistor ensures that the motor remains stopped when powered on.
* 	Large terminal terminals make wiring easier (10 - 22AWG) and power supply.
* 	With Arduino reset button.
* 	2 large terminal external power terminals guarantee logic and motor drive power separation.
* 	Compatible with Mega, Diecimila, and Duemilanove.
* 	All accessories are available from the Explorer's online shop.
* 	Download the easy-to-use Arduino software library for quick development.
* 	Support to drive 4 channel DC motor; or drive 2 channel stepper motor.
### Reminder
* 	Before upload the code to Arduino, please copy the AFMotor.h to the INSTALLED Arduino libraries, e.g., D:\Program Files\arduino-0021\libraries
* 	Then, re-open the Arduino IDE, and one can use the code.
* 	When the working current is up to 1A, must stick heat-sinks for the chip.

### How to Get?

### Download Center
* [source code(basic version)](https://github.com/smaringcom/Resources/blob/master/SourceCodeforBluetooth.rar)
which is controlled by bluetooth (control distance is about 10m or so), but also can be controlled by wifi (wifi has 100m control distance).
* [Android App for car](https://github.com/smaringcom/wiki/wiki/SoftWare#android-app-for-car).
* [DataSheet for L293D shield](https://github.com/smaringcom/Resources/blob/master/DataSheetforL293D.pdf)
* [Schematics](https://github.com/smaringcom/Resources/blob/master/L293DshieldScheme.png)
* [User Manual for L293D shield](https://github.com/smaringcom/Resources/blob/master/UserManualforL293DMotorShield.pdf)

### Q and A
* How many motors can I connect?
Up to four DC motors or two stepping motors and two steering motors (servo motors) can be connected at the same time.
There are the following options available:
1. Connect 4 DC motors and 2 steering gears
2. Connect 2 DC motors, 1 stepper motor and 2 steering gear
3. Connect 2 stepper motors and 2 steering gear
Which ports are connected to DC/stepper motors?
DC or stepping motors are not directly connected to Arduino. They are connected to the 74HC595 latch and then controlled by Arduino. You can't control the motor directly. You have to use the motor drive board library to drive the motor.
* Which ports of Arduino are occupied by this driver?
All six analog ports are not occupied. They can also be used as digital ports (pin14-19). These ports are generally used to connect sensors, etc.
Digital ports 2 and 13 are not occupied.
The first port is occupied
Digital Port 11: DC Motor #1/Step #1 (PWM)
Digital Port 3: DC Motor #2/Step #1 (PWM)
Digital Port 5: DC Motor #3/Step #2 (PWM)
Digital Port 6: DC Motor #4/Step #2 (PWM)
Digital ports 4, 7, 8 and 12 are occupied when using any DC or stepper motor. The DC or stepper motor is controlled by 74HC595 (series-parallel) latch.
If the following ports of the steering gear are used, they will be occupied:
Digital Port 9: Actuator Control #1
Digital Port 10: Actuator Control #2
How to connect unused ports?
Analog ports (0-5 can also be used as digital ports 14-19) are drawn in the lower right corner and you can use them directly.
Common abnormalities:
The following error occurred when I ran the sample code:
"Error: MSMotorShield. h: No such file or directory..."
Make sure that you install the MSMotorShield library file, and extract the attached library file into the libraries directory for Arduino installation purposes.
For example: D: Program Files arduino-0021 Libraries
Then reopen the Arduino IDE to use the sample code for reference.
* How to install libraries into Arduino IDE?
Install Arduino Compatible Full-Function Driver Board Library into Arduino file as attached (registration is required to see the attachment)
Just extract the library files in the attachment into the libraries directory for Arduino installation purposes
For example: D: Program Files arduino-0021 Libraries
Then reopen the Arduino IDE to use the sample code for reference.
If there are any suggestions on how to improve this introductory guide? The concept is not explained clearly? Need more sample code? 

