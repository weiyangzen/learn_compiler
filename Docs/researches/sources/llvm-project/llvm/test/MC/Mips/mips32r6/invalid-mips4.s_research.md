# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips4.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips4.s`
Rejects MIPS IV features under `mips32r6`: branch-likely FP conditionals, indexed FP memory ops (`ldxc1/lwxc1/sdxc1/swxc1`), and `prefx`. This is a clean feature-gating file with no alias complexity. It helps keep the r6 instruction set from regressing toward older indexed-memory support.
