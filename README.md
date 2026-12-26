# DeskHop Jr

A compact, single-board hardware variant of the open-source [DeskHop](https://github.com/hrvach/deskhop) fast desktop switching device. 
DeskHop Jr integrates the dual RP2040 microcontroller circuitry directly onto a single custom PCB alongside the digital isolator and USB connectors, eliminating the need for separate Raspberry Pi Pico daughterboards.

## Hardware Overview
* **Base Design:** Derived from the official DeskHop v.1 schematics by Hrvoje Cavrak.
* **Key Modifications:** Replaced the two off-the-shelf Raspberry Pi Pico boards with integrated RP2040 circuitry on a single custom KiCad PCB while retaining galvanic isolation and core switching functionality. Used color-coded LEDs to indicate side. 
* **Repository Contents:** Includes KiCad schematics (`.kicad_sch`), PCB layout (`.kicad_pcb`), project files (`.kicad_pro`), and Bill of Materials (BOM). *(Note: The custom 3D enclosure was designed independently from scratch, and is included in this repository "3D Printed Case").*

Bottom side of the board is exposed.
Minimal power and signal tracks on the bottom side, with silkscreen covering the exposed 1.1V power lines.


## Firmware
DeskHop Jr runs the official, **unmodified** DeskHop firmware.
* **Official Firmware Repository:** https://github.com/hrvach/deskhop
* **Pre-flashed Version:** `[e.g., v0.80]` — Download the exact corresponding source code and `.uf2` releases from the [DeskHop Releases page](https://github.com/hrvach/deskhop/releases).

## Photos

### Rev.2
![Rev.1 and Rev.2 side-by-side](https://github.com/ak66666/DeskHop_Jr/blob/main/Photos/Rev.2/DeskHop%20Jr.%20Rev.1%20and%202.jpg)
![Rev.1 Black Case](https://github.com/ak66666/DeskHop_Jr/blob/main/Photos/Rev.2/DeskHop%20Jr.%20Rev.1%20Black%20Case.jpg)
![Rev.1 White Case](https://github.com/ak66666/DeskHop_Jr/blob/main/Photos/Rev.2/DeskHop%20Jr.%20Rev.1%20White%20Case.jpg)

### Rev.1
![Top View](https://github.com/ak66666/DeskHopRP2040/blob/main/Photos/Rev.1/Top%20View.jpg)
![Back side](https://github.com/ak66666/DeskHopRP2040/blob/main/Photos/Rev.1/Bottom%20View.jpg)
![Front (connector) side](https://github.com/ak66666/DeskHopRP2040/blob/main/Photos/Rev.1/Connector%20Side%20View.jpg)


## Notice of Modification & Copyright
In accordance with Section 5(a) of the GNU General Public License v3.0, this project carries prominent notice of changes made to the original design:
* **Original DeskHop Design:** Copyright (C) 2023–2026 Hrvoje Cavrak
* **DeskHop Jr Hardware Modifications:** Copyright (C) 2024-2026 Alexander Karmanov — Modified on 2024-08-01 from DeskHop v.1 schematics to integrate RP2040 circuitry onto a single custom PCB.

## License
This hardware design and the accompanying pre-installed firmware are distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

You are free to copy, distribute, and modify these hardware files under the terms of the GPL-3.0, provided that any derivative works are also distributed under the GPL-3.0 with corresponding source files made available. See the [`LICENSE`](./LICENSE) file in this repository or visit https://gnu.org for the full license text.

This hardware and software are distributed in the hope that it will be useful, but **WITHOUT ANY WARRANTY**; without even the implied warranty of **MERCHANTABILITY** or **FITNESS FOR A PARTICULAR PURPOSE**. See the GNU General Public License for more details.

## Acknowledgments
* Huge thanks to **Hrvoje Cavrak** for creating and open-sourcing the original [DeskHop](https://github.com/hrvach/deskhop) project.

## Availability
DeskHop Jr is [sold on ETSY](https://www.etsy.com/ca/listing/1763041320)
