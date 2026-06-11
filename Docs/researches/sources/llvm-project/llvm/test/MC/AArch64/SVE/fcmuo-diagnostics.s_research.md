# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmuo-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmuo-diagnostics.s`
Negative test for `fcmuo`, mainly proving FP literals are not accepted and `.b` predicate-result forms are illegal, plus movprfx restrictions. It is a smaller validator for unordered FP compare parsing.
