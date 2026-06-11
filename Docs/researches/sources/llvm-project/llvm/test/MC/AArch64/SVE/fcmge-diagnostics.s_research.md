# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmge-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmge-diagnostics.s`
Negative test for `fcmge`, with the same invalid `.b` predicate-result check, literal restriction to `#0.0`, and movprfx diagnostics. It protects the parser contract for ordered FP compare-greater-or-equal.
