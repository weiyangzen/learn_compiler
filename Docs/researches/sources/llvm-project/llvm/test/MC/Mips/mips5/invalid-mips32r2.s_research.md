# Research: sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips32r2.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips32r2.s`
Rejects `di`, `ei`, `ext`, and `ins` when targeting `mips5`. The file is simple feature gating with no alias complications. Its role is to keep MIPS32r2 instructions from becoming accidentally accepted on MIPS5.
