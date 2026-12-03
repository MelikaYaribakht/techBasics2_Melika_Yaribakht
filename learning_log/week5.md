# Learning Log Entry 5: 10.11.2026

## Notes

* Unfortunately, I couldn't attend this class.
* I read the professor's slides, and a friend sent me photos and videos from the class, so I could follow what they did.
* I haven't built the exercises myself yet, but I want to try them, especially the joystick with the servos.

## What was covered

According to the slides and my friend's photos:

* The difference between a positional servo and a continuous servo.
* Controlling an SG90 servo with the Servo library.
* Making the servo move slower (fast in one direction, slowly back).
* Controlling the servo with a potentiometer using `analogRead()` and `map()`.
* Reading a joystick: two analog values (A0, A1) and the button on pin 2 with `INPUT_PULLUP`.
* Putting two servos together and moving them with the joystick (x and y), with the button to go back to the centre.
* Projects with servos, like animatronic eyes and a moving tail.

## What I have learned

* A positional servo turns from 0 to 180 degrees and the signal is the angle. A continuous servo turns all the way around and the signal is the speed.
* To make a servo move slowly, it moves in small steps with a short `delay()` in between.
* `map()` changes one range of values into another, for example 0–1023 from the potentiometer into 0–180 degrees.
* A joystick is basically two potentiometers and one button.

## What I liked

In my friend's videos the two servos moving with the joystick looked really cool. It also gave me the idea that a joystick could be useful for my final project.

## What was hard

Because I wasn't there, it was harder to understand how the servos and the joystick are connected in practice. The slides helped, but I need to build it myself to really understand it.
