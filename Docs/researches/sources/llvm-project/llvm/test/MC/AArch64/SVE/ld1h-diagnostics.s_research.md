# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1h-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1h-diagnostics.s`
Purpose: negative parser coverage for `ld1h`. Important checks enforce `mul vl` range `[-8,7]`, restricted predicates, single-register vector lists, scalar+scalar addresses requiring `lsl #1`, scalar+vector addressing with precise extend/shift requirements, vector-base immediate multiples of 2 in `[0,62]`, and MOVPRFX incompatibility. Integration role: reference for halfword load parsing/widening rules. Risks/study notes: this file shows how address constraints scale with element size.
