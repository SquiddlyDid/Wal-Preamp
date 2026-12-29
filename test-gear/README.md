# Test gear (work in progress)

Designs for boards made to test the preamp and the TAB1043. **None of them has been built or tested yet.** They are drafts: values, parts and connections may change once the boards are in use.

The first two folders hold the schematic (PDF), a parts list (CSV) and a 3D view of each board. Board layout files and Gerber files for these boards are not published. Those of the final drop-in replacement for the TAB1043 will be.

| Folder | Board | What it is for |
|---|---|---|
| `tab1043-test-board/` | TAB1043 test board, v0.1 (14 December 2026) | One 16-pin ZIF socket takes an original TAB1043 or a drop-in replacement. All four amplifier sections have identical test blocks, with switches for gain, load and bias, so a chip and a candidate can be measured under the same conditions. |
| `pickup-capture-and-replay/` | Capture adapter, draft v0.6 (14 December 2026) | Records the signal on each pickup input of the preamp while the bass is played through a working preamp, one channel per string lead. |
| `pickup-capture-and-replay/` | Replay adapter, draft v0.6 (14 December 2026) | Plays those recordings back into any preamp from a low impedance, so every preamp under test is given exactly the same performance. |
| `preamp-clone/` | Two-board copy of the preamp (3D view only, 15 December 2026) | A copy of the original two-board layout, to be used as a test bed while a drop-in replacement for the TAB1043 is developed. It exists solely for that purpose and is not for commercial sale. Only this picture is published, because copying the preamp is not the goal of this work; its schematic is the one in `schematics/`. |

The parts lists name suggested parts; they are not checked orders. The licence in the top-level README covers these files too.
