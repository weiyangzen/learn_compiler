# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/punpkhi.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/punpkhi.s`
Positive encoding test for `punpkhi`; only valid `.h <- .b` forms are exercised for `p0` and `p15`, with feature gating against `sve or sme` and unknown decode coverage. It integrates as a minimal opcode-locking test for this unpack-high predicate operation; study note: only one legal width progression is shown.
