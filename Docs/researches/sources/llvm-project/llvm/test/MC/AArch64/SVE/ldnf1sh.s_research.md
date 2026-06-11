# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sh.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sh.s`
Positive SVE-only `ldnf1sh` regression. Visible legal results are `.s` and `.d`, using only base `[x0]` and `mul vl` offsets; the file is small but important because it distinguishes valid widening result widths from the invalid `.h` tested in diagnostics.
