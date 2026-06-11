# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cntd.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntd.s`
Positive MC test for `cntd`, proving default spellings alias to `all`/`mul #1` and checking pattern encodings such as `pow2` and `#28`. Study it alongside `cntb/cnth/cntw` to see the top-byte opcode field variation by element size.
