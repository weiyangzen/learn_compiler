# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/facge-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/facge-diagnostics.s`
Negative test for `facge`, showing `.b` predicate-result forms are invalid and floating-point literals are not accepted. It also checks movprfx unpredictability, documenting that the instruction only exists for FP element widths with vector sources.
