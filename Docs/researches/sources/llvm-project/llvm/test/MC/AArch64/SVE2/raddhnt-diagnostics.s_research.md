# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnt-diagnostics.s`
Purpose: negative validation for `raddhnt`, mirroring `raddhnb-diagnostics.s` but for the top-half result form. Integration role is semantic coverage for rounding add-narrow-top. Study note: the only substantive distinction from the `b` file is the opcode family; operand rules are shared.
