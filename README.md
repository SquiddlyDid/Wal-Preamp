# Wal Mk II bass preamp: reverse-engineering notes

Schematics, a breadboard build, measurements of that build and a parts list for the two-board Wal Mk II bass preamp, traced from a 2007 instrument. Shared for repair and study.

**Status, 29 December 2026:** work in progress. Both boards have been traced and rung out with a meter. The two-breadboard version has been built, powered and measured with an audio analyser on 1 and 4 December. Each stage measured agrees with the figure calculated from the trace, mostly within 0.5 dB up to about 5 kHz. One figure differs: the bridge filter's low-end lift measures about +4 dB at 35 Hz against +5.9 dB calculated, and the cause is still to be checked. The measurements are of a breadboard copy fitted with new-old-stock TAB1043s, not of the original preamp, which has not been swept. They check the calculations. They do not confirm the trace. A soldered copy of the same circuit on solderable breadboard has since been assembled; it has not yet been powered or measured.

## Contents

| Folder | What is in it |
|---|---|
| `schematics/` | The KiCad schematic, draft v0.6 (three sheets), the same circuit drawn on one sheet (PDF and PNG), a comparison of the traced component values with the Kinkh and Dario schematics, and the KiCad schematic source files in `schematics/kicad/` |
| `breadboard/` | Build sheet v3 for a two-breadboard version, the wiring diagram for each board with every wire numbered (PDF and PNG), the wiring list (CSV) and a photo of the two boards as built. In `breadboard/solderable/`, top and underside drawings of the same circuit on solderable breadboard, and a picture of the bare board |
| `measurements/` | Five charts of the breadboard build measured against the calculations, with a note on how they were made and what they do not show |
| `analysis/` | An interim analysis of how the preamp works (v4, 6 December 2026): the circuit stage by stage, what was calculated and what the breadboard measured |
| `test-gear/` | Schematics, parts lists and 3D views of three test boards: a TAB1043 test board and a pair of adapters for recording and replaying the pickup signals. Also a 3D view of the two-board copy of the preamp. None of these has been built or tested yet |
| `parts/` | The parts list for one set, with supplier links and prices (spreadsheet and PDF), a later plan for the fixed resistors (spreadsheet and PDF), and pin maps for the three MEC pots |

## Reading the files

- Reference designators (R1, C1 and so on) follow the KiCad schematic, draft v0.6. The one-sheet drawing uses placement-map numbers (A1, B1 and so on) instead.
- The KiCad schematic is draft v0.6 of 11 December. It differs from draft v0.5 of 20 November in two places: how the pins of the volume push/pull switch are connected, and which pins of the four trimmers and the bridge filter pot are used. No component value has changed, and no other connection. The one-sheet drawing does not show those pins and is unchanged.
- The files in `schematics/kicad/` are the schematic only: the three sheets, the project symbols and a project file. They open in the schematic editor of KiCad 7 or later. The footprint names in the symbols refer to a library that is not published.
- PCB layout files and Gerber files are not published. `test-gear/preamp-clone/` holds a 3D view of the two-board copy of the preamp, and nothing else. Those boards have not been built or tested yet. They exist solely to help develop a drop-in replacement for the TAB1043 and are not for commercial sale.
- "Fretted" and "fretless" in the drawing notes are the two instruments studied. Folder names in those notes, such as "00 Working files", are working files that are not in this repository.
- The breadboard build has no transformer, and it was built and measured with fixed resistors and wire links in place of the pots and switches. Its parts list differs from the main one, and the build sheet says where.
- Hole names in the breadboard files follow an 830-point breadboard printed 63 to 1 from left to right, with row a at the top. Wire numbers (W1, W2 and so on) are the same in the diagrams, the build sheet and the wiring list, and each board has its own set.
- The drawings in `breadboard/solderable/` use a board that copies the 830-point layout hole for hole, with both boards on one panel and columns numbered 1 to 63 from the left on the top face. A picture of the bare board, seen from underneath, is in the same folder. Similar solderable breadboards can be bought on eBay and Amazon, and two separate ones do the same job; check how yours numbers its columns and whether its rails are split. The drawings add test points, header pins for the pots and switches and three break links to the v3 wiring, and mark the pins of the four transistors C, B and E.
- The analysis in `analysis/` is interim (v4, 6 December 2026). It says which figures were measured on the breadboard and which are only calculated. The original preamp itself has not been swept.
- The boards in `test-gear/` are designs only. None has been built or tested yet, so treat them as work in progress. The note in that folder says what each one is for.
- In the measurement charts, lines are calculated and dots are measured. The bridge curves include two values fitted to the bridge measurements. The note in `measurements/` explains.
- The original board carries an OEP A262A5E transformer, which is not on sale and has no published data. The parts list uses the A262A3E in its place.
- The resistor plan of 5 December covers the 55 fixed resistors and replaces the resistor lines of the parts list for a build on the original board layout. The resistor named in the parts list has a body 2.3 mm across, and the closest pair of standing resistors on the board is 2.37 mm apart.
- The pot pin maps show the three MEC pots from underneath, as measured on new parts. "Rev A" and "Rev B" in that sheet are board layouts that are not published, and the lugs of the volume pot are still to be checked.
- Prices and stock in the parts list were read on 23 and 24 November 2026, and those in the resistor plan on 4 and 5 December 2026. They will have changed.

## Changes

- **29 December 2026:** repository moved to this account; the earlier copy has been removed. Added the KiCad schematic source files, the MEC pot pin maps and the solderable-breadboard drawings. Later the same day: added the interim analysis, a picture of the bare solderable breadboard, the test-gear designs and a 3D view of the clone boards.
- **11 December 2026:** status updated after the breadboard was powered and measured. `measurements/` added. KiCad schematic replaced with draft v0.6. Resistor plan added to `parts/`. The comparison of component values moved from the top level into `schematics/`.
- **30 November 2026:** breadboard files brought to v3, with every wire numbered, and a tick sheet and photo added.
- **26 November 2026:** first upload.

## Acknowledgements

The schematic notes refer to earlier community traces by Kinkh and Dario.

## Disclaimer

This is an unofficial project and is not affiliated with or endorsed by Wal or Electric Wood. Names and trademarks belong to their owners. The material is offered as is, with no warranty that it is correct or fit for any purpose.

## Licence

The documents and drawings in this repository are licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) (CC BY-NC-SA 4.0). The full text is in the `LICENSE` file.

- You may copy, share and adapt them for non-commercial purposes.
- Credit this repository (SquiddlyDid, github.com/SquiddlyDid/Wal-Preamp) and say if you changed anything.
- Share adapted versions under the same licence.

As an additional permission, you may use these files when diagnosing and repairing instruments, including repair work you are paid for.

The licence covers the documentation in this repository only. It grants no rights in the Wal name, its trademarks or the original design.
