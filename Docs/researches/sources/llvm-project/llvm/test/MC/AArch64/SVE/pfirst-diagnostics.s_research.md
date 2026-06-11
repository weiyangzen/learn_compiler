# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/pfirst-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/pfirst-diagnostics.s`
Purpose: negative coverage for `pfirst`, ensuring the controlling predicate is unsuffixed and unqualified, and that the destination predicate is tied to the source predicate operand. Risk: predicate-iteration instructions have atypical operand conventions that are easy to misparse.
