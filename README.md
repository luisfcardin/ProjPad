# ProjPad — 3×3 USB Macro Pad

A nine-key USB macro pad with a rotary encoder for volume control,
red LED backlighting, and a custom PCB built around a XIAO RP2040.

**Status:** PCB design Finished. Firmware in progress.

![ProjPad PCB render](images/ProjPad.png)

## Design process

1. **Schematic** — I designed a 3×3 switch matrix and used a fourth
   column for the encoder's push button. Each red LED has its own. On the XIAO RP2040, I connected Rows 1–3 to D0, D1, and D2 and Columns 1–4 to D3, D10, D9, and D6, respectively. The encoder’s A and B signals connect to D8 and D7, respectively, and its common terminal connects to GND.
   220 Ω resistor so it only takes 3.2mA per LED.
2. **PCB layout** — To keep fabrication costs down, I limited the board to 102 mm × 102 mm. That turned out to be a good fit for the nine switches in a 3×3 grid and the rotary encoder beside them. I placed one red SMD LED just below each switch so the light would show around the keycaps.

    I chose a four-layer PCB with one inner layer for ground and the other for +3.3 V. I used vias to connect each LED resistor’s supply pad to the inner power plane, which freed up space on the outer layers for the switch matrix and encoder signals. Where space allowed, I left extra clearance between traces and avoided long, closely spaced parallel runs to reduce coupling between signals.
4. **Manufacturing** — I exported the Gerber and drill files for Rev 1.0 of my four-layer PCB from KiCad. Before placing the order, I ran KiCad’s design rule check (DRC) to check for unrouted connections and clearance issues. I also reviewed the Gerber preview to verify the board outline, mounting holes, and copper layers.
   JLCPCB fabricated the boards, and they’re on their way. Once they arrive, I’ll assemble the first board and test the LEDs, switch matrix, and rotary encoder.
6. **Firmware**
7. **Bring-up and testing** — Add what you verified on the assembled
   board once you have it.

## Project files

- [KiCad project and PCB layout](hardware/)
- [Gerbers and assembly positions](manufacturing/)
- [Bill of materials](BOM/)
- [Firmware](Firmware/)
