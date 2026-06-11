# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cntw.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntw.s`
Positive coverage for `cntw`, exercising canonical omission of `all`/`mul #1` and alternate patterns like `pow2` and `#28`. It belongs to the vector-length-scaled scalar-count family and helps detect accidental opcode table drift by element size.
