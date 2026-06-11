# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sw-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sw-diagnostics.s`
Negative diagnostics for signed-word non-fault loads `ldnf1sw`. It rejects `.s`, constrains `mul vl` offsets to `[-8, 7]`, requires `p0..p7`, expects a single-register list, and flags `movprfx` adjacency as unpredictable.
