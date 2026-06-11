# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r2/valid-fp64.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/valid-fp64.s`
Focused positive test for `-mcpu=mips32r2 -mattr=+fp64`; it checks that double-precision operations print `D64` `MCInst` variants and that `mfhc1/mthc1` are accepted in FP64 mode. Integration role is narrow but critical: it separates CPU choice from explicit FP register-width feature selection.
