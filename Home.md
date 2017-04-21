# Welcome to the Follow-and-Film wiki!
Here you will find all of the information relevant our Quad build. 

| Current Team Members | Major         | grad Year  |
|:--------------------:|:-------------:|:----------:|
| Connor               | ECE           | 2017       |
| Denis                | Mech          | 2020       |
| Hadi                 | ECE           | 2020       |

### Purpose:
------------
The idea was brought BU UAV by another club at the university looking to film their race car as they dove it around their test track. The main goal is to create an aftermarket product for all drone enthusiasts looking to add an autonomous video recording feature to their existing vehicle. The final deliverable will be composed of two pieces: The Vehicle Flight Controller and the GPS Transponder.

### The Transponder 
-------------------
Consists of an Arduino Mega 2560 microprocessor with an adafruit GPS shield and XBee Radio communication module. This component is responsible for obtaining latitude and longitude coordinates for the object you wish to track. The XBee radio then sends this information to the vehicle which can then adjust its course accordingly. 

### The Vehicle Flight Controller
---------------------------------
Consists of an Arduino Mega 2560, Adafruit GPS, XBee Radio module, IMU, Barometer, PWM->PPM conversion module, and a MAX455 MUX chip. This module is responsible for directing the Quad towards the object of interest (The Transponder). It will use the GPS coordinates sent to it from the moving object to calculate the appropriate yaw, pitch, roll and throttle commands necessary to guide the vehicle to the transponder. 


