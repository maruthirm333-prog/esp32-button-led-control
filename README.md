# ESP32 Button LED Control

Control an LED with a push button using ESP32.

## How it works
When the button is pressed (GPIO 18), the LED (GPIO 23) turns ON. When released, it turns OFF. Uses INPUT_PULLUP so no external resistor is needed.

## Components
- ESP32 Dev Board
- Push button
- LED + 220Ω resistor

## Wiring
| Component | ESP32 Pin |
|-----------|-----------|
| Button    | GPIO 18   |
| LED       | GPIO 23   |

## Part of
[EC Simplified](https://www.youtube.com/@ECSimplifiedKannada) — ESP32 beginner series

