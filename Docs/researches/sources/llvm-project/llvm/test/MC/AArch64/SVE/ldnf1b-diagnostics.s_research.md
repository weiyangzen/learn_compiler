# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1b-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1b-diagnostics.s`
Negative diagnostics for non-fault byte loads `ldnf1b`. It pins `mul vl` immediate range `[-8, 7]`, `p0..p7` predicates, single-register vector-list syntax, and `movprfx` rejection; unlike widening families, the visible destination widths `.b/.h/.s/.d` are all exercised as legal result classes elsewhere in this file set.
