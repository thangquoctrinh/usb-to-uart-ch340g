# USB to UART Converter (CH340G) with Auto-Downloader

A compact USB-to-UART converter PCB designed in **Altium Designer**, featuring an automatic bootloader circuit (DTR/RTS) for programming ESP32/ESP8266 and other microcontrollers.

## Features
- **USB-to-UART Bridge:** CH340G IC (`J4`) with 12 MHz crystal oscillator (`Y1`, `C6`, `C7`).
- **USB Interface:** USB Type-B connector (`J5`).
- **Power Supply:** 5V to 3.3V regulator (`U1` - LM1117) with jumper headers (`J1`, `J2`) for voltage selection.
- **Auto-Downloader Circuit:** Dual NPN BJT circuit (`Q1`, `Q2`) driven by `DTR` and `RTS` to control `EN` and `IO0`.
- **Status Indicators:** Dedicated `TX` and `RX` LEDs (`D1`, `D2` with 1kΩ resistors `R3`, `R4`).

## Pinout (`J3` - UART Header)
| Pin | Signal | Description |
| :-: | :----: | ----------- |
| 1 | `GND` | Ground |
| 2 | `EN` | Reset / Enable (Auto-reset) |
| 3 | `IO0` | Boot mode select (GPIO0) |
| 4 | `RX` | UART Receive |
| 5 | `TX` | UART Transmit |
| 6 | `5V` | 5V Power Output |
| 7 | `3V3` | 3.3V Power Output |

## Schematic & PCB Preview
![Schematic](docs/schematic.png)
![PCB 3D View](docs/pcb-3d.png)

> Full PDF schematic & board stack report: [docs/uart-to-usb-schematic.pdf](docs/uart-to-usb-schematic.pdf)

## Tools Used
- **ECAD:** Altium Designer