# Research: sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-8m-baseline.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-8m-baseline.s`
Purpose: checks that a far Thumb1 `b` on `thumbv6m` errors as out-of-range, but `thumbv8m.base` accepts it because branch relaxation is available. The file’s only real symbol is `Lfar2`, separated by `.space 2050`. Integration role is assembler relaxation policy by architecture level; risk is target-specific behavior drift.
