# ProjPad — 3×3 USB Macro Pad

A nine-key USB macro pad with a rotary encoder for volume control,
red LED backlighting, and a custom PCB built around a XIAO RP2040.

**Status:** PCB design in progress. Firmware planned.

<!-- Add the image line once you save your 3D render. -->
![ProjPad PCB render](hardware/images/macropad-3d.png)

## Design process

1. **Schematic** — I designed a 3×3 switch matrix and used a fourth
   column for the encoder's push button. Each red LED has its own
   220 Ω resistor.
2. **PCB layout** — Describe how you placed the switches, LEDs, and
   encoder, then explain one routing decision you made.
3. **Manufacturing** — Record the board revision you exported and
   what you checked before ordering.
4. **Bring-up and testing** — Add what you verified on the assembled
   board once you have it.

## Project files

- [KiCad project and PCB layout](hardware/)
- [Gerbers and assembly positions](manufacturing/)
- [Bill of materials](bom/)
- [Firmware](firmware/)
