# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsubr-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsubr-diagnostics.s`
Purpose: negative tests for predicated `shsubr`, covering the same aliasing, width, predicate-mode, and restricted-predicate rules as `shsub`. Integration role is semantic coverage for reversed signed halving subtract. Study note: the operand rules are identical; only result semantics/opcode differ.
