# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsubr.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsubr.s`
Purpose: positive coverage for `shsubr` across `.b/.h/.s/.d`, with legal predicated and plain `movprfx` sequences. Integration role is opcode regression coverage for reversed halving subtract. Study note: compare bytes against `shsub.s` to see how LLVM distinguishes reversed arithmetic variants.
