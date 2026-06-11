# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/freduction.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/freduction.s`
Purpose: tests floating reduction operations, ordered/unordered sum, min/max, and widening reductions, under `--M no-aliases`. Important symbols are `vfredosum`, `vfredusum`, `vfwredosum`, and `vfwredusum`, plus masked/unmasked forms and a destination-in-`v0` case. Integration role: validates reduction opcode families and canonical spellings, complementing alias coverage in `aliases.s`. Risk/study note: reductions use vector-scalar destination/source conventions (`.vs`), so this file is key for operand-order correctness.
