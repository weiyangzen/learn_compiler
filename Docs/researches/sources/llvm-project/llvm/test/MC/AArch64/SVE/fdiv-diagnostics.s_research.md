# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fdiv-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdiv-diagnostics.s`
- Diagnostic test for predicated vector `fdiv`.
- Validates three semantic constraints: tied source/destination operand equality, legal FP element widths only (`h/s/d`), and restricted predicate range `p0..p7`.
- Useful for understanding that the first data operand is tied to the destination in the predicated form.
