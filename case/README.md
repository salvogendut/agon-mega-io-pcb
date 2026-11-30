# Case: back panel with a PS/2 opening

> **This part is a rework of an existing case for the AgonLight2:**
> [Case for an AgonLight2 with an Arcade Joystick interface](https://www.thingiverse.com/thing:6852183) by
> *peteshobby*, available on Thingiverse. The case and all of its parts are peteshobby's design. The only change
> made here is an extra opening in the back panel.

The original case was designed for the AgonLight2 + Agon Arcade board. The Mega I/O PCB
([`../hardware`](../hardware/README.md)) fits it as well. The only part that needs changing is the back panel,
because it had no opening for the PS/2 mouse socket.

![modified back panel, outside view](agon_back_ps2.png)

| File | What |
| --- | --- |
| `agon_back_ps2.stl` | Replacement for the case's `agon_back.stl`: the original panel plus a 15.0 x 13.0 mm opening (1.5 mm corner radius) for the PS/2 socket |

Print `agon_base.stl`, `agon_top.stl` and `agon_front.stl` from the original Thingiverse download unchanged. The new
panel keeps the original file's orientation and coordinates, so it prints flat exactly like `agon_back.stl`.

## Where the opening is and why

- Horizontally it sits 25.4 mm beyond the *Joystick 2* cutout, the same spacing as the PS/2 socket and DE-9 on the
  board (the case's DE-9 cutouts already match the board's DE-9 positions).
- The panel hangs on the DE-9 jack screws, so the height is set relative to the DE-9s. A standard right-angle DE-9
  has its D centre 6.3 mm above the PCB, and the MD-60SM PS/2 body is 12.8 mm tall from the PCB. The opening runs
  from 0.6 mm above the board surface to 0.8 mm above the top of the socket body.
- The opening is the size of the socket's metal shell plus clearance, so the moulded body of a mouse plug can pass
  through the 1.75 mm panel and seat fully.

## Fit check of the PCB in this case

The checks were done against the case STL files, not a physical print.

- **Mounting:** the PCB keeps the Arcade board's two M3 holes, so it drops onto the same two pins in the base
  (board underside at 10.15 mm) and is clamped by the same sockets in the lid. The PCB's third hole, on the PS/2 end,
  has no pin in this case.
- **Width:** the PCB is 17.78 mm wider than the Arcade board on the PS/2 side. That side has about 12 mm of free
  space to the case wall.
- **Height:** the tallest parts (DE-9s and the PS/2 socket, about 12.8 mm) leave about 7 mm under the lid.
- **Support standoffs:** the base has two 5 mm standoffs under the board. The PCB (rev 1.0 as committed) keeps the
  pads clear of them, at 0.43 mm and 0.64 mm minimum, and marks both spots with pad keep-out areas
  (`CASE_STANDOFF_1/2`) so DRC flags any future part placed there.

## Licence

The original case is © peteshobby, licensed under
[Creative Commons Attribution](https://creativecommons.org/licenses/by/4.0/). `agon_back_ps2.stl` is a modified
version of the original `agon_back.stl`; the only change is the added PS/2 opening.
