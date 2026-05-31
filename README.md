# ESP32S3PD15W

**A 15 W USB-C powered ESP32-S3 LED-strip controller and development board.**

ESP32S3PD15W is a compact ESP32-S3-WROOM-1 board built to drive a 144-LED WS2812B strip while still behaving like a practical development platform. It prioritizes power delivery over the usual low-current dev-board formula: USB-C input, an efficient buck converter, level-shifted 5 V data outputs, and accessible GPIO for experiments.

<p align="center">
  <img src="docs/images/top_view.png" alt="ESP32S3PD15W PCB top render" width="100%">
</p>

## Why This Board Exists

Most ESP32 development boards are convenient for firmware work but awkward when the project needs real 5 V power for addressable LEDs. This board is designed around that use case:

- Drive WS2812B LED strips from a board-level 5 V power path.
- Use USB-C as the main input, with CC resistors configured for high-current 5 V sources.
- Convert 5 V to 3.3 V efficiently with a buck regulator instead of burning power in an LDO.
- Expose both native 3.3 V GPIO and 5 V level-shifted outputs for LED/data interfaces.
- Keep boot, reset, status LEDs, UART, and general-purpose controls available for development.

## Hardware At A Glance

| Area | Details |
| --- | --- |
| MCU | ESP32-S3-WROOM-1 module |
| Power input | USB-C, designed for up to 5 V / 3 A sources |
| Power output focus | Up to 15 W available for LED-strip use |
| 3.3 V rail | AP63203 buck converter |
| LED/data outputs | 4x 5 V level-shifted GPIO via 74AHCT125 |
| Native GPIO | 7x exposed 3.3 V GPIO |
| USB protection | USBLC6-2P6 ESD protection |
| User controls | Boot, reset, and general-purpose buttons |
| Status indicators | Multiple onboard LEDs |

## Schematic Preview

### Main Control And Power Sheet

<p align="center">
  <img src="docs/images/schematic/schematic-overview.svg" alt="ESP32S3PD15W main schematic sheet" width="100%">
</p>

### Board Layout Sheet

<p align="center">
  <img src="docs/images/schematic/schematic-board-layout.svg" alt="ESP32S3PD15W board layout schematic sheet" width="100%">
</p>

### BOM Sheet

<p align="center">
  <img src="docs/images/schematic/schematic-bom.svg" alt="ESP32S3PD15W BOM schematic sheet" width="100%">
</p>

## Project Files

| Path | Purpose |
| --- | --- |
| `ESP32_boardV1/ESP32_boardV1.kicad_pro` | KiCad project |
| `ESP32_boardV1/ESP32_boardV1.kicad_sch` | Main schematic |
| `ESP32_boardV1/ESP32_boardV1.kicad_pcb` | PCB layout |
| `ESP32_boardV1/production/` | BOM, position files, IPC netlist, and fabrication package |
| `Design documentation/` | Design notes and diagrams |
| `docs/images/` | README-ready board and schematic imagery |

## Manufacturing Outputs

The `production` folder contains generated assembly and fabrication collateral, including:

- BOM CSV
- Position CSV
- Designator export
- IPC netlist
- Packaged production ZIP

Review the KiCad files and production outputs before ordering boards, especially if component footprints or USB-C power assumptions change.

## Design Notes

- The board name expands to **ESP32-S3 Power Delivery 15 W**.
- The 5 V logic outputs are intended for WS2812B-style data inputs.
- The buck converter is used to reduce heat and preserve more of the available input power for LEDs.
- USB-C high-current behavior depends on the capabilities of the source and cable used.

