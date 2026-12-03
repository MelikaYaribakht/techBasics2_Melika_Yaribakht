# Learning Log Entry 4: 03.11.2026

## Notes

* I was in class and did the exercises myself.
* This week was about making sound and reading new kinds of inputs.
* I filmed my instrument at the end of the class: [video](media/week4_instrument.mp4)

## What we did

* Learned the difference between an active and a passive buzzer.
* Played different frequencies on a passive buzzer with `tone()` and controlled it through the Serial Monitor.
* Played a melody with the ToneMelody example and the `pitches.h` file.
* Read distances with an ultrasonic distance sensor and made a buzzer beep when something comes too close.
* Looked at similar sensors: infrared (IR) and PIR motion sensors.
* Connected a push button with a pull-down resistor and tried a pull-up resistor.
* Built a small instrument with a passive buzzer and several buttons.

## What I have learned

* An active buzzer has its own oscillator and plays one fixed tone. A passive buzzer needs a signal, so I can choose the pitch.
* `tone(pin, frequency)` makes a square wave and does not stop the rest of the code.
* The ultrasonic sensor sends a sound wave and measures how long the echo takes to come back. This is used for things like parking sensors.
* A button without a resistor gives random values. A pull-down resistor keeps it at 0, a pull-up resistor keeps it at 1.
* `INPUT_PULLUP` uses the Arduino's internal resistor, so I don't need an extra one. I used this for my instrument, so the wiring was much simpler.

## What I liked

The instrument was my favourite part. Every button plays a different note, and it was really fun to press them and hear the sound. It was the first time I felt like I built something real.

## What was hard

At first pull-up and pull-down were confusing for me, because with `INPUT_PULLUP` the button gives LOW when it is pressed and not HIGH. I had to think the other way around in my code. Connecting many buttons on the breadboard also needed some patience.
