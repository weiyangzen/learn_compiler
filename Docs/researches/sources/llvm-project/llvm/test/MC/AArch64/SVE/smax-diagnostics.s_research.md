# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/smax-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smax-diagnostics.s`
Negative test for `smax`; it validates signed immediate range `[-128,127]`, restricted predicate use for predicated vector-vector forms, and predicated-`movprfx` hazard for the immediate form. This file spans both the immediate and predicated binary variants of the mnemonic.
