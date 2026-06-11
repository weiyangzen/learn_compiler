# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmne-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmne-diagnostics.s`
Negative test for `fcmne`, rejecting `.b` predicate-result forms, forcing `#0.0` as the only legal literal, and checking movprfx constraints. It covers the not-equal branch of the FP compare-against-zero family.
