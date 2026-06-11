# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/revb.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revb.s`
Positive test for `revb`; valid widths are `.h/.s/.d`, and the file also checks legal `movprfx` adjacency plus standard encoding/disassembly paths. It complements `revh`/`revw` by showing the first level of lane-size restriction.
