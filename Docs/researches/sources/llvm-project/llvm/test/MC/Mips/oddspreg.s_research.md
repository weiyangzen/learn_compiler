# Research: sources/llvm-project/llvm/test/MC/Mips/oddspreg.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/oddspreg.s`
- Purpose/coverage: checks `.module oddspreg` emission and exact `.MIPS.abiflags` contents across O32, N32, and N64, while also assembling an instruction using odd FP registers.
- Notes: This is the positive counterpart to the nooddspreg tests. It is a good reference for how ABI flag bytes differ across ABIs even when the same directive text is used.
