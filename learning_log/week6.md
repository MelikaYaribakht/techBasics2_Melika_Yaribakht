# Learning Log Entry 6: 17.11.2026

## Notes

* I was in class and built the exercises myself.
* This week was about stepper motors. I put a paper arrow on my motor, so I could see how far it turns.
* My first part was broken and didn't work, so the professor gave me a new one, and then everything worked.

![My stepper motor setup](media/week6_stepper.jpg)

## What we did

* Learned when to use a stepper motor and how it works.
* Connected a 28BYJ-48 stepper motor with a ULN2003 driver board and a power module with a 9V battery.
* Used the cheapStepper library and `moveDegrees()`.
* Compared `move()` and `moveTo()`.
* Learned about blocking and non-blocking functions.
* Stopped the motor with a touch sensor.
* Added two LEDs (red and blue) to show the direction of the motor.
* Looked at bigger NEMA motors, their drivers and how to "home" a stepper with a limit switch.

## What I have learned

* A stepper motor moves in small steps. It is very precise and strong at low speed, but it needs a driver and the code depends on the motor.
* "Steps per revolution" is how many steps one full turn needs.
* The motor and the Arduino must share the same ground when the motor has its own power.
* A stepper motor doesn't know its real position, so `moveTo()` only works from where the code thinks it is.
* Blocking functions like `moveDegrees()` pause the whole sketch. With the non-blocking versions I can read the touch sensor while the motor is moving.

## What I liked

It was nice to see the paper arrow turn exactly the way I wrote it in the code. Making the LEDs light up for each direction made it easy to understand what the motor is doing.

## What was hard

At the beginning nothing worked because one part was broken, and I didn't know if the mistake was in my wiring or in my code. After the professor changed it, it worked. There were also many wires this time (driver, power module, sensor, LEDs), so I had to check everything carefully. Blocking and non-blocking functions were new for me and I needed some time to understand them.
