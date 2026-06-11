# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvt-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvt-diagnostics.s`
Negative tests for bidirectional `fcvt` forms between `z?.h` and 2-register `.s` lists. It validates list length/alignment and element-width legality, and distinguishes generic invalid operands from the more specific “invalid element width” for `{z0.s-z1.s}, z0.s`. Study note: this file documents both source-to-list and list-to-destination spellings accepted by the instruction family.
