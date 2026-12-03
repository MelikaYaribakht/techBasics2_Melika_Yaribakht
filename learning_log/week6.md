# Learning Log Entry 6: 17.11.2026

## Notes

* I was in class and built the exercises myself.
* I put a paper arrow on my motor, so I could see how far it turns.
* One part was broken at first, so the professor gave me a new one, and then it worked.

![My stepper motor setup](media/week6_stepper.jpg)

## What we did

* Learned how a stepper motor works.
* Connected a stepper motor with a driver board and a power module.
* Made the motor turn with `moveDegrees()`.
* Stopped the motor with a touch sensor.
* Added a red and a blue LED to show the direction.

## What I have learned

* A stepper motor moves in small steps, so it is very exact.
* It needs a driver board, and the motor and Arduino need the same ground.
* Some functions stop the whole code while the motor moves (blocking). With non-blocking functions I can still read the sensor.

## What I liked

It was nice to see the paper arrow turn exactly the way I wrote it in the code. The LEDs made it easy to see which way the motor is turning.

## What was hard

At the beginning nothing worked, and I didn't know if it was my wiring or my code. In the end the part was broken. There were also a lot of wires this time, so I had to check everything carefully.
