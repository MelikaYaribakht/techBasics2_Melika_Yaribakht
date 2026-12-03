# Learning Log Entry 7: 24.11.2026

## Notes

* I was in class and followed the exercises.
* This week was about DC motors, transistors and relays.

## What we did

* Compared servo, stepper and DC motors.
* Controlled a DC motor with a transistor and a diode.
* Changed the speed with `analogWrite()` and a potentiometer.
* Used a button to switch the motor on and off.
* Tried a relay module.

## What I have learned

* The Arduino is too weak to power a motor directly, so we use a transistor as a switch.
* The diode protects the Arduino from the motor.
* A relay is a switch that keeps the Arduino safe from bigger power.
* To use a button as an on/off switch, I have to save the state in the code.

## What I liked

I liked the relay, because you can hear it click. It's cool that a small Arduino can control something bigger.

## What was hard

I had to be careful to put the transistor in the right direction. The on/off button code also took me some time.
