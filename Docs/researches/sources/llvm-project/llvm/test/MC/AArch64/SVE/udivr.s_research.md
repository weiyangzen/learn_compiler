# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/udivr.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udivr.s`
Positive regression for `udivr` on `.s` and `.d`, again with legal `movprfx` pairings and exact encodings. It complements `udiv.s` and collectively pins forward/reverse divide opcode tables.
