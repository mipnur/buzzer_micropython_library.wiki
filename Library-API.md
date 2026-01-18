# Class: buzzer

---
## Constructor


```python
buz = buzzer(14)
```

This creates a buzzer object using a PWM-capable GPIO pin.

---
## Method: tone()

```python
tone(note, duty, duration)
```

This plays a single tone, and has this parameters:


* `note`: Frequency in Hz

* `duty`: PWM duty cycle (0–65535)

* `duration`: Duration in seconds

---
## Method: melody()

`melody(note, duty, duration, dura)`

This plays a sequence of notes and has these parameters:

* `note`: List of frequencies

* `duty`: PWM duty cycle

* `duration`: List of durations (seconds)

* `dura`: Pause between notes (seconds)

