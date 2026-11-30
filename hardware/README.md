# Agon Mega I/O - PCB

A proper circuit board for the Mega I/O adapter: **two Atari/Sega DE-9 joystick ports and a PS/2 mouse port** for the
AgonLight2, plugged straight into its 34-pin GPIO connector. It replaces the breadboard + level-shifter-module build
described in the [main README](../README.md) and uses exactly the same GPIO pins, so the controller test program
(`bin/Joytest.bin`) and any software written for the breadboard version work unchanged.

| Front | Rear |
| --- | --- |
| ![3D render, connector side](images/agon-mega-io-3d-front.png) | ![3D render, GPIO side](images/agon-mega-io-3d-rear.png) |
| **Top** | **Bottom** |
| ![3D render, top](images/agon-mega-io-3d-top.png) | ![3D render, bottom](images/agon-mega-io-3d-bottom.png) |

> [!WARNING]
> **This board is an UNTESTED PROTOTYPE.** Rev 1.0 passes KiCad ERC and DRC (including schematic parity) with zero
> errors or warnings, but it has **not been fabricated or tested yet**. It is provided as is, without warranty of any
> kind. Anyone who builds or uses it does so entirely at their own risk. We are not responsible for any damage to the
> AgonLight2, controllers, mouse or any other equipment, or for any other issues caused by building or using this
> board.

## Board at a glance

- 93.98 x 50 mm, 2 layers, 1.6 mm FR-4, GND pour on both sides. All parts are through-hole.
- The mechanical layout follows the *Agon Arcade* board (EightBitsWide, PCBWay community). It uses the same depth,
  the same 2x17 socket position and the same DE-9 positions and spacing, and its two M3 holes are kept in place. The
  board is 17.78 mm wider on the left to fit the PS/2 socket next to the joysticks, plus a third M3 hole at that end.
  The extra width stays inside the AgonLight2's own width.
- **J1** is a right-angle 2x17 female socket whose body overhangs the top edge. It plugs into the AgonLight2's
  right-angle GPIO box header, so the board lies flat behind the computer with all ports facing away from it.

## Circuit

[Schematic (PDF)](docs/agon-mega-io-schematic.pdf)

![schematic](images/agon-mega-io-schematic.png)

| Block | Parts | Why |
| --- | --- | --- |
| Joystick inputs (12 lines) | U1, U2 CD74HC4050 at 3.3 V; RN1/RN2 10k pull-ups to 5 V; RN3/RN4 1k series | The 4050's inputs tolerate 5 V even when it runs at 3.3 V, so it is a clean, fast 5 V to 3.3 V buffer. Pull-ups make passive Atari sticks and unplugged ports read "not pressed". The 1k resistors limit the current if software ever drives these eZ80 pins as outputs (Port C doubles as UART1). |
| SELECT | U3 74AHCT125 at 5 V; R1 10k pull-up; R2/R3 100R | PB5 is 3.3 V, which is below a 5 V HC part's input threshold. The AHCT gate has TTL thresholds and drives a hard 5 V push-pull edge into both pads, which 6-button pads need for their µs timing. R1 holds SELECT high while PB5 is still an input after reset, so 2-button (Console8-style) software reads buttons B/C. Each port has its own gate and 100R, so a short on one port doesn't affect the other. |
| PS/2 mouse | Q1/Q2 TN0702N3-G; R4/R5 4.7k to 5 V; R6/R7 10k to 3.3 V | CLK and DATA are open-drain and bidirectional, so they use the classic MOSFET shifter, the same circuit as the BSS138 modules on the breadboard. The TN0702's threshold is at most 1.0 V, so it switches fully on 3.3 V of gate drive; a 2N7000 isn't guaranteed to. |
| Power | F1 0.5 A PTC, C1/C2 10 µF, C3-C5 100 nF, D1 power LED | Everything that leaves the board on a cable (DE-9 pin 5, PS/2 pin 4) is behind F1. A shorted cable or a wrong device (e.g. an Amiga mouse button on pin 5) trips the fuse instead of pulling down the Agon's 5 V rail. |

### AgonLight2 GPIO pins used

| AL2 pin | Signal | Use |
| --- | --- | --- |
| 4 | +5V | Board 5 V (through F1) |
| 5 | GND | Ground |
| 34 | +3.3V | 3.3 V side of the level shifters |
| 18, 20, 22, 24 | PC1, PC3, PC5, PC7 | Joystick 1 up / down / left / right (also Z / Y / X / Mode) |
| 14, 16 | PD5, PD7 | Joystick 1 A/B (DE-9 pin 6), Start/C (DE-9 pin 9) |
| 17, 19, 21, 23 | PC0, PC2, PC4, PC6 | Joystick 2 up / down / left / right |
| 13, 15 | PD4, PD6 | Joystick 2 A/B, Start/C |
| 26 | PB5 | SELECT (DE-9 pin 7 on both ports) |
| 9, 8 | ESP26, ESP27 | PS/2 mouse CLK, DATA |

Pins **1 (VBAT), 2 (+5V USB), 3 and 33 (GND)** are deliberately not connected. If the socket is ever pushed in one
column off, or upside down, the board then can't short a supply rail (the battery, USB 5 V or an eZ80 pin) to ground.

### Differences from the breadboard version

- The mouse is powered from **pin 4 (+5V)**, not pin 2. Pin 2 is the raw USB 5 V input and is dead when the AL2 runs
  from its battery.
- SELECT is driven push-pull at 5 V instead of through a pull-up level shifter, so edges are fast even with two pads
  on long cables.
- Joystick lines are buffered one way (pad to Agon), with series resistors on the eZ80 side.

## Bill of materials

Machine-readable: [`production/agon-mega-io-bom.csv`](production/agon-mega-io-bom.csv)

| Ref | Qty | Part | Notes |
| --- | --- | --- | --- |
| U1, U2 | 2 | CD74HC4050E (DIP-16) | CD4050BE also works |
| U3 | 1 | SN74AHCT125N (DIP-14) | SN74HCT125N also works. **Not** 74HC125 (its input threshold is too high for 3.3 V) |
| Q1, Q2 | 2 | TN0702N3-G (TO-92, S-G-D) | Logic-level, Vgs(th) ≤ 1.0 V |
| RN1, RN2 | 2 | 10k x 6, bussed, SIP-7 (Bourns 4607X-101-103LF) | **Polarised**: dot = pin 1 = common |
| RN3, RN4 | 2 | 1k x 6, isolated, SIP-12 (Bourns 4612X-102-102LF) | |
| R1, R6, R7 | 3 | 10k axial | |
| R4, R5 | 2 | 4.7k axial | |
| R2, R3 | 2 | 100R axial | |
| R8 | 1 | 1k axial | LED current, about 3 mA |
| C1, C2 | 2 | 10 µF 16 V electrolytic, 5 mm diameter, 2 mm pitch | Polarised |
| C3, C4, C5 | 3 | 100 nF ceramic, 5 mm pitch | |
| F1 | 1 | 0.5 A hold radial PTC, 5.1 mm pitch (Bourns MF-RHT050) | MF-R050 / RXEF050 also fit |
| D1 | 1 | 3 mm LED, any colour | |
| J1 | 1 | 2x17 female header, **right angle**, 2.54 mm | |
| J2, J3 | 2 | DE-9 **male**, right angle, PCB mount, 25 mm mounting holes, 2.77 x 2.84 mm pin grid | Footprint expects about 7.7 mm from the front pin row to the flange; 8.x mm parts just sit slightly back from the edge |
| J4 | 1 | Mini-DIN-6 female right angle, CUI Devices / Same Sky **MD-60SM** | Footprint follows the current layout (date codes after 03/2022) |
| - | 3 | DIP sockets (2x 16-pin, 1x 14-pin) | Optional, recommended |

## Ordering

Upload [`production/agon-mega-io-gerbers.zip`](production/agon-mega-io-gerbers.zip) (Gerbers + Excellon drill
files) to any PCB fab. Choose 2 layers, 1.6 mm and 1 oz copper; the board needs nothing tighter than 0.2 mm
track/clearance and 0.3 mm drills. The PS/2 socket's shield tabs use plated slots (0.9 mm wide), which the usual
hobby fabs (JLCPCB, PCBWay, ...) handle.

## Assembly

1. Resistors R1-R8, then the SIP networks RN1-RN4. **RN1/RN2:** the dot (common pin) goes on the square pad.
2. IC sockets (or the ICs), notch towards the marking on the silkscreen.
3. C3-C5, then the electrolytics C1/C2 (+ on the square pad), the LED (cathode = square pad, flat side) and F1.
4. Q1/Q2 with the flat face matching the silkscreen (S-G-D order, source on the square pad).
5. DE-9s, PS/2 socket, and J1 last, with its body overhanging the top edge.

Bring-up: before fitting the ICs, plug the board into the AL2. Check that D1 lights, and measure 5 V on DE-9 pin 5 /
PS/2 pin 4 and 3.3 V at U1/U2 pin 1. Then power off, fit the ICs and run `bin/Joytest.bin`.

## Case

The board fits peteshobby's 3D-printable
[AgonLight2 + Arcade case](https://www.thingiverse.com/thing:6852183). Print its base, lid and front panel
unchanged, and use [`../case/agon_back_ps2.stl`](../case/README.md) as the back panel: it is the original panel plus
an opening for the PS/2 socket. The two support standoffs in the case base meet the underside of this board at the
`CASE_STANDOFF_1/2` keep-out areas, so keep those areas free of pads if you move parts.

## Files

| Path | What |
| --- | --- |
| `agon-mega-io.kicad_pro` / `.kicad_sch` / `.kicad_pcb` | KiCad 10 project |
| `agon-mega-io.kicad_sym`, `agon-mega-io.pretty/`, `agon-mega-io.3dshapes/` | Project libraries: PS/2 symbol + MD-60SM footprint/3D model, board-edge 2x17 socket, PTC 3D model |
| `production/` | Gerber/drill zip (plus the unzipped files) and the BOM |
| `docs/agon-mega-io-schematic.pdf` | Schematic |
| `images/` | 3D renders and a schematic preview |
