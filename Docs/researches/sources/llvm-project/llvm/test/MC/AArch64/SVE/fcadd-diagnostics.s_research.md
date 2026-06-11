# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcadd-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcadd-diagnostics.s`
Negative coverage for complex add `fcadd`, enforcing tied destination/source, restricted predicate range, and legal complex rotations (`90` or `270` only). This file documents that rotation validation is a first-class parser concern for complex arithmetic opcodes.
