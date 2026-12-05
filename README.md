# ATtiny2313 development board (KiCad)

A 2-layer through-hole training board for the **ATtiny2313** microcontroller. It has its own power supply, LEDs, buttons, a programming header and pin headers for the I/O ports, so you can try out AVR programs without a breadboard.

| Top | Bottom |
|---|---|
| ![top](docs/render_top.png) | ![bottom](docs/render_bottom.png) |

## What's on the board

| Block | Details |
|---|---|
| Power | DC jack → 2W10M bridge rectifier (so the supply polarity doesn't matter) → 7805 regulator → 5 V, with 100 µF / 100 nF decoupling and a green power LED. The 5 V rail is also brought out on J1. |
| Clock | 10 MHz crystal with 27 pF load capacitors |
| LEDs | 8 red LEDs with 680 Ω resistors. Jumpers on J2 connect each LED to its PORTB pin (PB0–PB7), so you can disconnect any LED you don't need. |
| Buttons | 2 push buttons to ground on PD2/INT0 and PD3/INT1, so they can trigger external interrupts |
| Programming | 6-pin ISP header (MOSI, MISO, SCK, RESET, 5 V, GND) |
| I/O headers | J5 brings out PORTB (PB0–PB7). J6 brings out PORTD (PD0–PD6) and GND. |
| Mounting | 4 × M3 holes |

## Design

- **Schematic:** provided by the course ([`docs/schematic.pdf`](docs/schematic.pdf)). I did the component placement and routing.
- **Layout:** 2 layers, 100 × 80 mm. Almost all the routing is on the bottom layer, which also has a copper fill. The top is for the components, so the board is easy to make at school.
- **Checks:** the design rule check finds no electrical problems: 0 unconnected pads and no clearance or short-circuit errors. The only warnings left are for silkscreen text touching pads or the board edge.

The footprints came from the school's component library. They're saved inside the board file, so the project opens without that library. KiCad will warn that the library itself is missing.

Made for the computer-aided electronics design course at VAMK. Open `kitti.kicad_pro` with KiCad 10.
