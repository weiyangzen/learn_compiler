# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/st1b.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/st1b.s`
Purpose: positive tests for SME2 multi-vector byte stores `st1b`.
Important symbols/configuration: covers 2-vector and 4-vector tile-slice lists, predicate-as-counter operand `pn*`, register-offset addressing (`[xN, xM]`) and VL-scaled immediate addressing (`[xN, #imm, mul vl]`).
Dependencies/integration: depends on assembler/parser support for predicate registers, grouped Z lists, and two SME2 addressing modes.
Risks/study notes: no diagnostics file is present here, so illegal addressing/list forms are not covered in this subset.
