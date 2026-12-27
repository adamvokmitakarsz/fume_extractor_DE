# FUME EXTRACTOR

This is a quick project for my Digital Electronics class for extra marks.

The criteria were to:

* Build something on avr
* Program on registers
* Try to touch on everything that was mentioned in the labs

So I built a simple fume extractor and light for soldering based on an Arduino Nano clone. Atleast the control part, currently it's only on a breadboard and has no chassis, but it's enough for the demo.

## How it works

* Plug it in and it's on
* You set the fan speed or light intensity with the potentiometer
* Pressing the button toggles between setting the fan speed and light intensity
* A 1602 I2C Display shows the current status.

https://github.com/user-attachments/assets/1d7e221e-a1a0-449e-af34-cb8d33c90a0c

## Notes and limitations

* This project was written in AVR C using PlatformIO. I tried to do things simply and logically.
* The 12V regulator is fed off of the 5V output of the Nano, meaning that the system has a tendency to brownout, especially when quickly increasing the fan's speed.
* I want to add a fan with a tach output, both for speed monitoring and starting the fan. Fans (and motors in general) need a higher start-up current, so I want to drive it at a 100% duty cycle until it starts spinning.
* The I2C display is seemingly not too reliable, with the display sometimes just not working. My hardware could definitely be at fault but it may also be the I2C display library I used.
* The schematic is as follows:
  ![Electrical schematic of the system](./schematic/Schematic_FumeExtractor_2026-12-26.png)
