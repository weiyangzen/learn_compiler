# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/umax-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umax-diagnostics.s`
Negative test for `umax`, covering immediate domain `[0,255]`, restricted predicates for predicated vector-vector form, and predicated-`movprfx` incompatibility for the immediate form. The file shows `umax` has both immediate and predicated register forms, each with different hazard rules.
