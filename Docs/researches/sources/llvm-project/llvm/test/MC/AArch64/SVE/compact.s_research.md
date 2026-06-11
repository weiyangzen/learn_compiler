# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/compact.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/compact.s`
Positive test for `compact` only on `.s` and `.d`, and it expects failure even under plain `+sme`, documenting that the accepted features are `sve` or `sme2p2`. Integration role: regression coverage for newer feature gating and for disassembly of compaction operations.
