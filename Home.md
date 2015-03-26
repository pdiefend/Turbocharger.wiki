# Intro
The Turbocharger Arduino motor driver is a motor driver designed to amplify the abilities for Arduino robot control. This driver board includes encoder counters, an on-board motor driver, and serial communication headers to be as adaptable as possible for projects needing small motors with encoders.

# Features and Ratings
## Dual DC Motor Driver

* ST-L298P Quad H-Bridge Motor Driver
* Up to 48V motors and up to 2A per motor.
* Up to 4A if both channels are used together
* If 1A or less current is used, no heat sink or forced air cooling necessary

## Dual Quadrature Encoder Inputs

* LS/CSI LS7366R-S Serial Encoder Counter from US Digital
* 32-bit reconfigurable quadrature encoder counters
* SPI enabled to reduce microcontroller utilization

## Designed for Arduino Uno

* All communications are designed for 5V. A 3.3V board may be used if the pins are 5V tolerant. MISO (digital pin 12) is a 5V output from the encoder counters and will damage a 3.3V board.

# Caution:
Before Making Connections

1. Ensure your power supply is ABLE to have the Negative DC Output connected to the common ground for the system. There are some power supplies in the wild that create a neutral->ground fault when the negative output from the supply is connected to ground. The driver will force a common ground to all supplies.

2. Add an appropriate sized fuse between the positive terminal of the power supply and the driver board. The driver is able to handle 3A for 100us, more than this will destroy the driver. Ask for help in fuse sizing if you are inexperienced.

3. If the Motor voltage is greater than 12V, make sure the Vin_enable jumper is cleared to prevent damage to the Arduino.
Finally, check all connectors for potential shorts before applying power.

# Using Turbocharger

Move to [Pin Connections](https://github.com/pdiefend/Turbocharger/wiki/Pin-Connections) to Arduino to learn where everything is connected.
