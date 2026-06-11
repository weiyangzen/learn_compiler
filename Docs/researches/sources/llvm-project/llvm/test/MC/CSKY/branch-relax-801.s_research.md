# Research: sources/llvm-project/llvm/test/MC/CSKY/branch-relax-801.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/branch-relax-801.s`
Purpose: tests branch relaxation on CK801 vs CK802, where the same source expands differently depending on available branch forms. Important structure is paired `jbf/jbt/jbr` around a 600-`nop` gap; integration is assembler relaxation/layout, with risk around choosing wrong widened opcodes or bad target recalculation.
