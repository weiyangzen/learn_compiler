# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-multiply-instructions.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-multiply-instructions.s`
- Purpose: encodes HI/LO accumulate instructions in microMIPS.
- Important symbols/config: tests `madd`, `maddu`, `msub`, `msubu` in little and big endian.
- Integration/risk/study notes: minimal coverage, but it protects opcodes that are later explicitly rejected on microMIPS32r6.
