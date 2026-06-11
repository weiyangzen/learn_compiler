# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips5.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips5.s`
Very small rejection test for `luxc1` and `suxc1` under `mips32r6`. It exists to protect indexed FP load/store feature gating without the noise of a larger file. Because coverage is so narrow, any adjacent MIPS V instructions must be tested elsewhere.
