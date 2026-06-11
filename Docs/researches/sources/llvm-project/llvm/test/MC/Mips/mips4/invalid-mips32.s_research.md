# Research: sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips32.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips32.s`
Checks pre-MIPS32 diagnostic rules while targeting `-mcpu=mips4`: `sync 1` must reject nonzero `s-type`, and `mfc0/mtc0/mfc2/mtc2` must reject nonzero selectors. The file is about message quality, not ISA absence. It protects specialized diagnostics that differ from generic “feature not enabled” failures.
