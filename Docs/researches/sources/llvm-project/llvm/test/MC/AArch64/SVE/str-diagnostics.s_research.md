# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/str-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/str-diagnostics.s`
Negative test for SVE `str` of predicate and full `z` registers, pinning `mul vl` offset bounds `[-256,255]` and rejecting element-width suffixes like `z0.b`. Integration role is semantic validation for the generic scalable-register store, with the main study note being that full `z`/`p` registers are stored unsuffixed.
