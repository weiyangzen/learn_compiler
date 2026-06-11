# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsub.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsub.s`
Purpose: positive encode/decode coverage for `shsub` across `.b/.h/.s/.d`, including legal predicated and plain `movprfx` cases. Integration role is opcode regression and MOVPRFX compatibility coverage for signed halving subtract. Study note: the prefixed cases parallel `shadd.s`, useful for checking family consistency.
