# Learning Log Entry 8: 01.12.2026

## Notes

* Unfortunately, I couldn't attend this class.
* I read the slides, and my friend sent me photos and videos from the class.
* The class had two parts: ideas for the final project, and communication between Arduino and Python.

## What was covered

According to the slides and my friend's photos:

* Inspiration for final projects: LEDs, sound, sensors and motors, games and interfaces, displays.
* Projects from students of earlier years.
* Strategies and the process for the final project (idea, research, shopping list, power, pitch).
* Installing `pyserial` and finding the Arduino's port with `check_ports.py`.
* Reading temperature and humidity from a DHT11 sensor and printing the values in Python.
* Sending a "BLINK" command from Python to make the LED on pin 13 blink twice.

## What I have learned

* With serial communication the Arduino and Python can talk in both directions: sensor data to Python, or commands from Python to the Arduino.
* Only one program can use the serial port at a time, so the Serial Monitor must be closed when Python connects.
* On a Mac the port is called something like `/dev/cu.usbmodem…` and it changes with another USB port.
* For the final project it is better to start simple and not use too many new things at the same time.

## My project idea

After reading the slides I decided on my final project: **CutBox**, a small box with buttons and a joystick to control Premiere Pro while I edit videos. The Arduino sends the button presses over serial to a Python script, which presses the keyboard shortcuts. So this week's topic is exactly what I need for my project.

## What was hard

I missed the part where everyone set up Python together, so I still have to do it alone at home. This is the first thing I want to try before I start my project.
