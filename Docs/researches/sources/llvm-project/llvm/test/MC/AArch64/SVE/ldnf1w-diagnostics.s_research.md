# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1w-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1w-diagnostics.s`
Negative diagnostics for non-fault word loads `ldnf1w`. The file enforces `mul vl` range `[-8, 7]`, `p0..p7`, single-register list syntax, and `movprfx` rejection for both `.s` and `.d` result families.
