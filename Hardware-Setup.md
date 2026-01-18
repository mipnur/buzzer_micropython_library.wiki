# Hardware Setup

The passive buzzer must **not be connected directly** to a GPIO pin.
An **NPN transistor** is used to safely drive the buzzer.

---

## Components

- Raspberry Pi Pico / Pico W
- Passive buzzer (5 V, 16 Ω)
- NPN transistor
- 1 kΩ resistor
- Breadboard and jumper wires

---

## Wiring

- Pico GPIO → **1 kΩ resistor** → Transistor base
- Transistor emitter → GND
- Transistor collector → Buzzer
- Other buzzer pin → 5 V

---

## Notes

- The transistor specifications are validated using the attached datasheet.
- This setup prevents GPIO damage and ensures sufficient current for the buzzer.
