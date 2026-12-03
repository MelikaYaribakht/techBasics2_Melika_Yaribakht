# Learning Log Entry 7: 24.11.2026

## Notes

* I was in class and followed the exercises.
* This week we finished the movement topic with DC motors, transistors and relays.

## What we did

* Compared servo, stepper and DC motors and where each one is used.
* Controlled a DC motor with an NPN transistor (2N2222), a resistor and a diode.
* Switched the motor with `digitalWrite()` and changed its speed with `analogWrite()`.
* Controlled the speed with a potentiometer and `map()`.
* Used a button as a toggle switch (press once = on, press again = off).
* Learned about H-bridge motor controllers and MOSFETs.
* Used a relay module to switch the motor with a separate 9V battery.

## What I have learned

* The Arduino pin can't give enough current for a motor, so a transistor works as a switch: a small current at the base controls a bigger current between collector and emitter.
* The diode protects the electronics from the voltage spike the motor makes when it stops.
* The motor needs about 100/255 to start turning, and a short "kick" at full speed helps.
* With only a transistor the motor turns in one direction. To change direction I would need an H-bridge.
* A relay keeps the control circuit separate from the power circuit, so it can even switch higher voltages.
* For the toggle button, I need to save the on/off state separately from the button state.

## What I liked

I liked the relay, because you can hear it click when it switches. It was interesting to see that a small Arduino can control something much bigger in a safe way.

## What was hard

The transistor was new for me, and I had to be careful to put it in the right direction. The toggle-switch logic in the code also took me some time to understand.
