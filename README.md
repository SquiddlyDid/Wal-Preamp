# Wal Mk II bass preamp: reverse-engineering notes

Schematics, a breadboard build, measurements of that build and a parts list for the two-board Wal Mk II bass preamp, traced from a 2007 instrument. Shared for repair and study.

## See the two boards in 3D

Click a board to open it in your browser. Turn it round, and lift the parts off by type or, for resistors and capacitors, by value. It works on a phone too.

| [Board A, neck](https://squiddlydid.github.io/Wal-Preamp/3d-view/board-a.html) | [Board B, bridge](https://squiddlydid.github.io/Wal-Preamp/3d-view/board-b.html) |
|---|---|
| [![Board A in 3D](3d-view/board-a.png)](https://squiddlydid.github.io/Wal-Preamp/3d-view/board-a.html) | [![Board B in 3D](3d-view/board-b.png)](https://squiddlydid.github.io/Wal-Preamp/3d-view/board-b.html) |

These show the design of a copy of the preamp, meant only as a test bed. It has not been built yet and is not for sale. Tracks and part numbers are left out.

## Purpose

The goal is to enable any owner of a Wal bass to repair a Wal preamp, either themselves or by employing a qualified electronics engineer.

The ultimate goal is to publish in full (schematics, PCB layout, Gerber files and test data) a drop-in replacement for the TAB1043, the quad op-amp the preamp is built round, which is long obsolete and in short supply.

The PCB layout and Gerber files of the preamp clone are not published, because copying the preamp is not the goal of this work: the clone is only a test bed. The PCB layout and Gerber files of the final drop-in replacement for the TAB1043 will be published.

## Approach

The work runs in these steps. The status of each is given in brackets.

1. **Trace the original.** Ring out both boards of an original preamp and draw the schematic. (Done.)
2. **Characterise the TAB1043 on paper.** Collect what the handbook says about the chip and work out how the Wal biases it. (Done.)
3. **Build it on breadboard.** Build the traced circuit on breadboard and measure each stage against the calculations. (Done; see `measurements/`.)
4. **Build a clone.** Make a copy of the two boards to use as a test bed. (Boards designed, not yet built.)
5. **Verify the schematic.** Measure the breadboard and the clone against the original preamp. If all three agree, the trace is right. (To do.)
6. **Measure the TAB1043.** Measure original chips on the test board: bandwidth, slew rate, input range, supply current and noise, at the bias settings the Wal uses. (Test board designed, not yet built.)
7. **Record a Wal pickup.** Record the signal on each string lead of the pickups while a bass is played, using the capture adapter. (Adapter designed, not yet built.)
8. **Design the candidates.** Design a number of drop-in replacements for the TAB1043: modern op-amps on small carrier boards, and a discrete design. (In progress.)
9. **Replay the recording.** Play the pickup recording back into the clone preamp through the replay adapter, so every candidate is given exactly the same performance. (To do.)
10. **Measure every candidate the same way.** Each candidate goes through the same tests as the original chip, first on the test board and then in the clone preamp: the response of each stage, the supply current, the noise, stability across the working range of the battery, and the output it gives from the replayed recording. The best match is the candidate whose results sit closest to those of original TAB1043s in the same sockets. (To do.)
11. **Publish.** Publish the resulting drop-in design in full, with its schematics, PCB layout, Gerber files and test data. (To do.)

**Status, 31 December 2026:** work in progress. Both boards have been traced and rung out with a meter. The two-breadboard version has been built, powered and measured with an audio analyser on 1 and 4 December. Each stage measured agrees with the figure calculated from the trace, mostly within 0.5 dB up to about 5 kHz. One figure differs: the bridge filter's low-end lift measures about +4 dB at 35 Hz against +5.9 dB calculated, and the cause is still to be checked. The measurements are of a breadboard copy fitted with new-old-stock TAB1043s, not of the original preamp, which has not been swept. They check the calculations. They do not confirm the trace. A soldered copy of the same circuit on solderable breadboard has since been assembled. Its first layout had the chips the wrong way round, which was found before any chip was powered; the layout has been corrected and the board is being reworked to match. It has not yet been powered with chips fitted, or measured.

## Contents

| Folder | What is in it |
|---|---|
| `schematics/` | The KiCad schematic, draft v0.6 (three sheets), the same circuit drawn on one sheet (PDF and PNG), a comparison of the traced component values with the Kinkh and Dario schematics, and the KiCad schematic source files in `schematics/kicad/` |
| `breadboard/` | Build sheet v3 for a two-breadboard version, the wiring diagram for each board with every wire numbered (PDF and PNG), the wiring list (CSV) and a photo of the two boards as built. In `breadboard/solderable/`, top and underside drawings and a wiring list (CSV) of the same circuit on solderable breadboard, corrected on 31 December 2026, and a picture of the bare board |
| `3d-view/` | Interactive 3D models of the two clone boards, revision B, one web page each, with a picture of each board |
| `measurements/` | Five charts of the breadboard build measured against the calculations, with a note on how they were made and what they do not show |
| `analysis/` | An interim analysis of how the preamp works (v4, 6 December 2026): the circuit stage by stage, what was calculated and what the breadboard measured |
| `test-gear/` | Schematics, parts lists and 3D views of three test boards: a TAB1043 test board and a pair of adapters for recording and replaying the pickup signals. Also a 3D view of the two-board copy of the preamp. None of these has been built or tested yet |
| `parts/` | The parts list for one set, with supplier links and prices (spreadsheet and PDF), a later plan for the fixed resistors (spreadsheet and PDF), and pin maps for the three MEC pots |

## Reading the files

- Reference designators (R1, C1 and so on) follow the KiCad schematic, draft v0.6. The one-sheet drawing uses placement-map numbers (A1, B1 and so on) instead.
- The KiCad schematic is draft v0.6 of 11 December. It differs from draft v0.5 of 20 November in two places: how the pins of the volume push/pull switch are connected, and which pins of the four trimmers and the bridge filter pot are used. No component value has changed, and no other connection. The one-sheet drawing does not show those pins and is unchanged.
- The files in `schematics/kicad/` are the schematic only: the three sheets, the project symbols and a project file. They open in the schematic editor of KiCad 7 or later. The footprint names in the symbols refer to a library that is not published.
- The PCB layout and Gerber files of the preamp clone are not published, because copying the preamp is not the goal of this work. `test-gear/preamp-clone/` holds a picture of the two clone boards, and `3d-view/` holds the interactive 3D models. The models show the board outline, the holes and pads and the parts, in simplified shapes; they contain no tracks. Those boards have not been built or tested yet. They exist solely to help develop a drop-in replacement for the TAB1043 and are not for commercial sale.
- The PCB layout and Gerber files of the final drop-in replacement for the TAB1043 will be published in full once the design is chosen and tested.
- "Fretted" and "fretless" in the drawing notes are the two instruments studied. Folder names in those notes, such as "00 Working files", are working files that are not in this repository.
- The breadboard build has no transformer, and it was built and measured with fixed resistors and wire links in place of the pots and switches. Its parts list differs from the main one, and the build sheet says where.
- Hole names in the solderless breadboard files (the v3 files in `breadboard/`) follow an 830-point breadboard printed 63 to 1 from left to right, with row a at the top. If yours is printed 1 to 63 from left to right, do not follow them hole by hole; see the note on mirrored boards below. Wire numbers (W1, W2 and so on) are the same in the diagrams, the build sheet and the wiring list, and each board has its own set.
- The drawings in `breadboard/solderable/` use a board that copies the 830-point layout hole for hole, with both boards on one panel and columns numbered 1 to 63 from the left on the top face. A picture of the bare board, seen from underneath, is in the same folder. Similar solderable breadboards can be bought on eBay and Amazon, and two separate ones do the same job; check how yours numbers its columns and whether its rails are split. The drawings add test points, header pins for the pots and switches and three break links to the v3 wiring, and mark the pins of the four transistors C, B and E. The CSV file in that folder lists every part, wire, break link and test point by hole.
- **Mirrored boards: check this before you build.** Hold the board with row a at the top. If the columns run 63 to 1 from left to right, use the v3 files in `breadboard/`. If they run 1 to 63, use the files in `breadboard/solderable/`. The two layouts are not interchangeable. Copying one onto the other board by hole name turns it into a mirror image, and a chip's pin order cannot be mirrored: the supply ends up on the wrong pins.
- If you downloaded the solderable-breadboard drawings dated 29 December 2026, do not build from them. They made exactly that mistake. In the corrected files the notch of each chip faces column 1 (pin 1 in f27), and the parts and wires around the two sockets have moved to suit. The corrected layout has been checked against the v3 wiring list, connection by connection, but it has not yet been proved by a working board.
- The analysis in `analysis/` is interim (v4, 6 December 2026). It says which figures were measured on the breadboard and which are only calculated. The original preamp itself has not been swept.
- The boards in `test-gear/` are designs only. None has been built or tested yet, so treat them as work in progress. The note in that folder says what each one is for.
- In the measurement charts, lines are calculated and dots are measured. The bridge curves include two values fitted to the bridge measurements. The note in `measurements/` explains.
- **Filter pots:** the build sheet (page 3) offers the Bourns PDB182-GTRB2-254MN as a linear 250k dual. It is not one. It has a blend taper (MN), in which the two halves do not track each other, so it does not suit the filters. Use one of the other pots in that table.
- The original board carries an OEP A262A5E transformer, which is not on sale and has no published data. The parts list uses the A262A3E in its place.
- The resistor plan of 5 December covers the 55 fixed resistors and replaces the resistor lines of the parts list for a build on the original board layout. The resistor named in the parts list has a body 2.3 mm across, and the closest pair of standing resistors on the board is 2.37 mm apart.
- The pot pin maps show the three MEC pots from underneath, as measured on new parts. "Rev A" and "Rev B" in that sheet are board layouts that are not published, and the lugs of the volume pot are still to be checked.
- Prices and stock in the parts list were read on 23 and 24 November 2026, and those in the resistor plan on 4 and 5 December 2026. They will have changed.

## Changes

- **1 January 2027:** interactive 3D models of the two clone boards added in `3d-view/`.
- **31 December 2026:** solderable-breadboard drawings corrected and a wiring list added. The drawings of 29 December had both chips the wrong way round and have been removed. Notes added on mirrored boards and on a filter pot in the build sheet that is not suitable.
- **29 December 2026:** added the KiCad schematic source files, the MEC pot pin maps and the solderable-breadboard drawings. Later the same day: added the interim analysis, a picture of the bare solderable breadboard, the test-gear designs and a 3D view of the clone boards. Purpose and approach added.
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
