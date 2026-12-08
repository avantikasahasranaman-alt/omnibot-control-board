# Omnibot Control Board

A KiCad schematic for an STM32-based robot controller. The design brings together a microcontroller, two linear regulators, a programming connector, and three servo symbols on one sheet.

![Omnibot control-board schematic exported from KiCad](docs/Omnibot.svg)

## Schematic overview

| Block | Components shown |
| --- | --- |
| Microcontroller | STM32F103C8Tx (U1) |
| Power | Battery input symbol (BT1), AMS1117-3.3 (U2), and AMS1117-5.0 (U3) |
| Programming and debug | Tag-Connect TC2030-NL SWD connector (J1) |
| Actuation | Three servo symbols (M4, M5, M6) |

## Open the design

Open [`hardware/Omnibot.kicad_sch`](hardware/Omnibot.kicad_sch) directly in KiCad Schematic Editor. The file was authored in KiCad 8.0. The [SVG export](docs/Omnibot.svg) is available for browsing without KiCad.

If you have the matching KiCad project and board files, place them next to the schematic in `hardware/`. Open the project file to use its original settings.

## Design status

This repository documents the schematic stage. KiCad 10.0.8 successfully opened the supplied file for export and reported 54 errors and 20 warnings in its [Electrical Rules Check](docs/erc-report.rpt). Findings include unconnected pins, undriven power inputs, dangling wires, and differences between embedded symbols and the KiCad 10 libraries. Review the findings under the original project settings before proceeding to PCB layout or fabrication.

Several resistors and capacitors still use generic values or lack assigned footprints. The supplied sheet shows servo symbols and their surrounding circuitry. Include the separate H-bridge schematic or board if it was part of the project. Layout, firmware, and hardware test results can be added when available.
