# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/subr.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/subr.s`
Positive encode/decode matrix for `subr` predicated vector and immediate forms across supported widths, plus legal `movprfx` pairings. Its integration role is the reverse-subtract counterpart to `sub.s`, locking both encodings and canonical immediate pretty-printing (`#255, lsl #8` displayed as `#65280`).
