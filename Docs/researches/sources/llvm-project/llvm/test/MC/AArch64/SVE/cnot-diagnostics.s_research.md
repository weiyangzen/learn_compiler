# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cnot-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cnot-diagnostics.s`
Small negative test for `cnot`, focusing only on restricted predicate range and element-width matching. It is a narrow parser regression test: if predicate-class or type-checking logic changes, this file will fail early.
