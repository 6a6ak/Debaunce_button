# Arduino push-button debounce

The button on pin 12 toggles the Arduino Uno’s built-in LED on pin 13. The LED starts on, and each press flips it once.

## Schematic

![Arduino Uno wiring with a push-button from 5 V to D12 and a 10 kΩ pull-down resistor from D12 to GND](schematic.svg)

The schematic follows the wiring in [diagram.json](diagram.json). The LED is built into the Uno, so it needs no external wiring.

## Why debounce a button?

When a mechanical button is pressed or released, its contacts can bounce for a few milliseconds. During that time, the Arduino can read several changes between HIGH and LOW from a single press. If the sketch toggled the LED on every change to HIGH, one press could flip it twice and leave it where it started.

The sketch restarts a 20 ms timer whenever the pin reading changes. Once the reading stays steady for 20 ms, the sketch accepts the new state. The 10 kΩ pull-down resistor keeps pin 12 LOW while the button is idle. Pressing the button connects the pin to 5 V, so a stable HIGH toggles the LED. A stable LOW registers the release so the next press can toggle it again.

## Try it in Wokwi

Start the simulation and open the Serial Monitor. It shows `LED: ON` at startup. Click the green button or press Space. The first press should print `LED: OFF`, and the next should print `LED: ON`. Holding the button down should produce one line, and releasing it should produce none. The serial output makes it easy to count the toggles even if the LED changes too quickly to see.

For a physical Uno, upload `Debaunce_button.ino` and open the Serial Monitor at 9600 baud.
