# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cntp-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntp-diagnostics.s`
Negative test for `cntp`, concentrating on the destination register being an `x` register and on legal predicate operands. It checks that the first predicate is a full predicate register and not a typed/restricted variant that the instruction does not accept.
