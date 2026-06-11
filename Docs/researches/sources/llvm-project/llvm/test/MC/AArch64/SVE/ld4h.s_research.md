# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4h.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4h.s`
Positive `ld4h` regression for SVE and SME. Besides standard base/`mul vl`/scalar+scalar coverage, it includes wraparound list `{ z31.h, z0.h, z1.h, z2.h }`, which is the key edge case proving cyclic sequential register handling for four-element lists.
