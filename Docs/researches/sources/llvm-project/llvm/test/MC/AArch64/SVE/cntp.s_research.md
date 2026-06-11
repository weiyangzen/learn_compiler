# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cntp.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntp.s`
Positive MC coverage for `cntp x0, p15, p0.{b,h,s,d}`. This is an integration test for predicate-popcount encoding across element widths and for the disassembler’s typed suffix emission on the counted predicate operand.
