# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sdivr.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdivr.s`
Positive test for `sdivr`; only `.s/.d` forms are legal, and the file mirrors `sdiv.s` with different opcode bytes plus legal `movprfx` examples. Study note: it is primarily a byte-level distinction from `sdiv`.
