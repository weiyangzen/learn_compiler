# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uabd-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uabd-diagnostics.s`
Very small negative test for predicated `uabd`, checking only the restricted predicate rule (`p0..p7`, unsuffixed). Its narrow scope suggests other operand legality is already well covered elsewhere; this file exists to prevent accidental predicate-class regression.
