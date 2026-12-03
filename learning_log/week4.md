# Learning Log Entry 4: 03.11.2026

## Notes

* I was in class and did the exercises myself.
* I filmed my little instrument at the end: [video](media/week4_instrument.mp4)

## What we did

* Learned about active and passive buzzers.
* Played different notes and a melody with a passive buzzer.
* Used an ultrasonic sensor to measure distance.
* Connected push buttons with pull-up and pull-down resistors.
* Built a small instrument with buttons and a buzzer.

## What I have learned

* An active buzzer plays only one tone, but with a passive buzzer I can choose the note with `tone()`.
* The ultrasonic sensor measures distance with sound, like a parking sensor.
* A button needs a pull-up or pull-down resistor, otherwise the values are random.
* `INPUT_PULLUP` uses a resistor inside the Arduino, so the wiring is easier.

## What I liked

The instrument was my favourite part. Every button plays a different note and it was really fun to play with it. It was the first time I felt like I built something real.

## What was hard

Pull-up and pull-down were confusing at first. With `INPUT_PULLUP` the button gives LOW when you press it, so I had to think the other way around in my code.
