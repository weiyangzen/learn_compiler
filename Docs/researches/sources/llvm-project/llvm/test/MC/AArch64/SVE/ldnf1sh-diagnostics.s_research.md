# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sh-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1sh-diagnostics.s`
Negative diagnostics for signed-halfword non-fault loads `ldnf1sh`. It rejects `.h`, enforces `mul vl` range `[-8, 7]`, restricts predicates, requires single-register lists, and checks `movprfx` unpredictability wording.
