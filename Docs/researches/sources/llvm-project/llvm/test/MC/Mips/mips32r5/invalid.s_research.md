# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid.s`
Extensive operand-validation suite for r5: it checks COP0/COP2 selector immediates (`3-bit`), invalid GPR/FPR/COP register numbers, general-load `32-bit signed offset` diagnostics, and FPU/COP memory forms that still require `16-bit signed offset` plus valid register classes. This file is less about ISA gating and more about parser/operand verifier correctness; study note: the diagnostic texts themselves reveal which address forms LLVM expects in this mode.
