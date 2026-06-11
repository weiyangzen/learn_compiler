# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/relax-thumb2-branches.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/relax-thumb2-branches.s`
Purpose: tests conditional branch relaxation between wide and narrow Thumb encodings based on target distance. `ble Lfoo` must become wide over a 258-byte gap, while `ble Lbaz` stays narrow over 256 bytes. Study note: this is pure encoding/relaxation coverage; it does not inspect relocations.
