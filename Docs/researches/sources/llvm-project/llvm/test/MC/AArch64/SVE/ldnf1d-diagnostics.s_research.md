# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1d-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1d-diagnostics.s`
Negative diagnostics for `ldnf1d`. The visible rules are narrow: `mul vl` offsets in `[-8, 7]`, predicates restricted to `p0..p7`, single-register vector-list syntax, and `movprfx` unpredictability; this is mostly a parser-safety net rather than a broad semantic test.
