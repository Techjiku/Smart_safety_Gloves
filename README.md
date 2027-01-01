<div align="center">

# Smart Safety Glove

### A TECHJIKU engineering project

Wearable assistance prototype built with ESP8266, buttons, LCD and audible alerts.

[![TECHJIKU](https://img.shields.io/badge/TECHJIKU-Organisation-111111?style=for-the-badge&logo=github)](https://github.com/Techjiku) [![Website](https://img.shields.io/badge/Website-techjiku.co.in-0A7B83?style=for-the-badge&logo=googlechrome&logoColor=white)](https://techjiku.co.in)

[Organisation](https://github.com/Techjiku) · [Website](https://techjiku.co.in) · [Instagram](https://instagram.com/techjiku) · [Contact](mailto:jikutech@gmail.com)

</div>

---

> **Organisation:** TECHJIKU — *Engineering ideas into practical technology.*  
> **Leadership:** [Jaishree45](https://github.com/Jaishree45) — Co-Founder & CTO (as listed on the leadership GitHub profile).  
> **Project note:** This repository documents project-specific implementation, setup and limitations. Refer to the sections below before building or deploying.

---

A button-driven wearable assistance prototype built around an ESP8266 board. The glove lets a wearer display a simple request or emergency message and receive audible feedback, using controls that are easy to identify and operate.

> **Project status:** This is an electronics prototype. It is not a certified medical device, personal alarm, or emergency-response system. Do not rely on it as the only way to request help.

## Features

- Three dedicated buttons for water, food, and emergency requests.
- 16×2 I²C LCD for displaying the selected message.
- Buzzer patterns that distinguish ordinary requests from the emergency alert.
- Input pull-ups for the push buttons.
- Compact ESP8266-based control firmware.

## Hardware

| Component | Purpose |
| --- | --- |
| Wemos D1 mini / compatible ESP8266 board | Main controller |
| 16×2 I²C LCD (address `0x27`) | Message display |
| 3 push buttons | Water, food, and emergency inputs |
| Buzzer | Audible feedback |
| Battery / regulated power supply | Portable power |
| Jumper wires and prototype board | Connections and assembly |

## Pin connections

The pin assignments below match `Arduino ide Code/Smart_Gloves.ino`.

| Signal | ESP8266 pin |
| --- | --- |
| Water button | `D5` |
| Food button | `D6` |
| Emergency button | `D7` |
| Buzzer | `D3` |
| LCD | I²C (`Wire` default pins for the selected board) |

The buttons use `INPUT_PULLUP`: connect each button between its GPIO pin and GND. Confirm the LCD address and pin mapping for your exact board before powering the circuit.

## How it works

1. On startup, the LCD is initialised and displays **All is Fine**.
2. The firmware continuously checks the three buttons.
3. A button press displays the matching request:
   - Water — two short buzzer beeps.
   - Food — three short buzzer beeps.
   - Emergency — a repeating alternating short/long alert while the emergency button remains pressed.
4. When no button is active, the display returns to **All is Fine**.

## Getting started

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Install ESP8266 board support and select the board that matches your hardware.
3. Install a compatible **LiquidCrystal_I2C** library.
4. Open `Arduino ide Code/Smart_Gloves.ino`.
5. Check the pin assignments and LCD I²C address.
6. Connect the board, select its serial port, and upload the sketch.
7. Test each button and buzzer pattern before fitting the circuit into the glove.

## Repository structure

```text
.
├── Arduino ide Code/
│   └── Smart_Gloves.ino
├── images/
└── README.md
```

## Notes and possible improvements

- Add debouncing and non-blocking buzzer timing for more responsive input handling.
- Add battery-level monitoring and a low-battery indication.
- Consider wireless notifications only with a reliable communication path and a clearly defined receiver.
- Use an enclosure and strain relief so wiring cannot pull loose during use.
- Test the device with the intended wearer and provide an alternative way to call for help.

## Contributing

Suggestions, wiring improvements, and tested firmware changes are welcome. Include your board model, library version, wiring details, and steps to reproduce any issue.

## Licence

No licence is currently declared in this repository. Add a `LICENSE` file to define reuse and contribution permissions.
