# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/shadd.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shadd.s`
Purpose: positive coverage for `shadd` across `.b/.h/.s/.d`, plus legal predicated and plain `movprfx` cases. Integration role is opcode regression and MOVPRFX compatibility coverage for signed halving add. Study note: the two prefixed cases show that `shadd` permits both prefix forms when the destination matches.
