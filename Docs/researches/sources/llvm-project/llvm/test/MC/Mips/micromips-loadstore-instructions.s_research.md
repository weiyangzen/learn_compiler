# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-loadstore-instructions.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-loadstore-instructions.s`
- Purpose: comprehensive load/store encoding test for microMIPS integer memory ops, including compressed multi-register forms.
- Important symbols/config: checks endian-specific encodings and selected `MCInst`s for `lb/lbu/lh/lhu/lw/sb/sh/sw`, atomic-ish forms `ll/sc/lwu`, indexed `lwxs`, register list ops `lwm16/lwm32/swm16/swm32`, and paired `swp/lwp`.
- Integration/risk/study notes: this file captures a large amount of operand normalization, including aliases like `lwm`/`swm` selecting 16- vs 32-bit forms based on base register and offset.
