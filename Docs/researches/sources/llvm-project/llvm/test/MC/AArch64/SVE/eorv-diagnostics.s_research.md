# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/eorv-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eorv-diagnostics.s`
Negative coverage for reduction `eorv`, checking legal result register width, restricted predicate syntax, and movprfx sequencing. This file mainly protects operand-shape validation for scalar reductions from vector lanes.
