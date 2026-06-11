# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/nand-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nand-diagnostics.s`
Purpose: diagnostic checks for predicate `nand`. It requires `.b` predicate element suffixes and zeroing behavior (`p?/z`) only. Risk/study note: predicate-logic mnemonics have strict suffix/mode rules unlike Z-register logical ops.
