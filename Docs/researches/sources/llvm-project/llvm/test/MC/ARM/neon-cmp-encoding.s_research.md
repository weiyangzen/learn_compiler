# Research: sources/llvm-project/llvm/test/MC/ARM/neon-cmp-encoding.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-cmp-encoding.s`
Purpose: encodes classic NEON comparisons `vceq/vcge/vcgt/vtst`, zero-compare forms, reversed aliases (`vclt`, `vcle`), and absolute compares (`vacge/vacgt`, plus `vaclt/vacle` aliases). Dependencies/integration: this file is essential for alias directionality, because several mnemonics are defined as the same compare with operands swapped or compared against zero; study notes should separate true opcodes from alias-generated spellings.
