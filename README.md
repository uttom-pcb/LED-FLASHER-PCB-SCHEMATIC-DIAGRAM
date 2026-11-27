# LED FLASHER PCB SCHEMATIC DIAGRAM
KiCad schematic and PCB layout for an alternating dual-LED blinker using BC548 transistors, verified with 0 DRC errors/warnings and documented with 2D/3D renders.
# LED Flasher PCB (Astable Multivibrator)

A dual-LED astable multivibrator blinker circuit designed in **KiCad** (`9–12 V` DC supply) using two `BC548` NPN transistors.

## Circuit Overview
- **Topology:** Astable multivibrator (alternating LED flasher)
- **Power Supply:** 9–12 V DC (`BT1`)
- **Switching Elements:** `Q1`, `Q2` (`BC548` NPN transistors)
- **Timing & Bias Components:** `100uF` electrolytic capacitors (`C1`, `C2`), `22k` resistors (`R3`, `R4`), and `1k` current-limiting resistors (`R1`, `R2`)
- **Indicators:** Two LEDs (`D1`, `D2`)

## Verification & Status
- **DRC Status:** Passed with **0 Errors** and **0 Warnings**
- **Unconnected Items:** 0
- **Pinout Check:** Verified `BC548` pin mapping (`1 = Collector`, `2 = Base`, `3 = Emitter`) against schematic and footprint
- **3D Check:** Inspected top and bottom views in KiCad 3D Viewer for component placement, clearances, and silkscreen readability

## Repository Contents
- **Schematic & PCB Files:** KiCad project files (`.kicad_sch`, `.kicad_pcb`, etc.)
- **Design Documentation:** PDF documentation containing schematic, 2D layout, 3D views, and DRC verification screenshots

## Notes Before Assembly
- Double-check electrolytic capacitor (`C1`, `C2`) and LED (`D1`, `D2`) polarity before soldering.
- Verify `BC548` (`TO-92`) pin orientation on your specific batch/footprint before powering up the board.
