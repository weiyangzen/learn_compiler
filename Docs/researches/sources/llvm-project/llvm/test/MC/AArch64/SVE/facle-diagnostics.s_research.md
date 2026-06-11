# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/facle-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/facle-diagnostics.s`
Negative test for `facle`, again rejecting `.b` predicate-result forms and FP literals, and checking movprfx sequencing. This file matters because `facle` is mostly an alias surface over `facge` with reversed operands.
