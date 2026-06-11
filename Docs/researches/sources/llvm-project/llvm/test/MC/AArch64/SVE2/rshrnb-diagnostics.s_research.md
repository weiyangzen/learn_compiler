# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnb-diagnostics.s`
Purpose: negative tests for `rshrnb`, covering immediate ranges that depend on source width, rejecting invalid same-width forms, and banning post-`movprfx` execution. Integration role is operand/immediate validator coverage for rounding shift-right narrow bottom instructions. Study note: the immediate ranges `[1,8]`, `[1,16]`, `[1,32]` are the compact semantic core of the instruction family.
