# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2d-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2d-diagnostics.s`
Negative diagnostics for `ld2d`. The same list-shape rules as `ld2b` apply, but scalar+scalar addressing here explicitly requires `lsl #3`; this file is wording-sensitive and will break on even small diagnostic text changes.
