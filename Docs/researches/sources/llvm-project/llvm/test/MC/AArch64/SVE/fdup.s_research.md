# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fdup.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdup.s`
- Large positive table for `fdup` immediate encodings over the entire supported FP-immediate lattice.
- Disassembly canonicalizes to `fmov`, so this file doubles as alias behavior coverage; it also checks SVE/SME gating and unknown decode behavior.
- Study note: this is effectively the unpredicated counterpart to `fcpy.s`, sharing immediate encoding rules but different instruction semantics and `movprfx` restrictions.
