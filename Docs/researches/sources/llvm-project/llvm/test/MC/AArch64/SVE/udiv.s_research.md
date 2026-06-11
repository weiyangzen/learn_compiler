# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/udiv.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udiv.s`
Positive encode/decode regression for `udiv` on `.s` and `.d`, with legal `movprfx` pairings and exact bytes. Integration role is standard predicated arithmetic coverage for unsigned division, including disabled-SVE decode fallback.
