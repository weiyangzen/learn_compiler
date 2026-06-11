# Research: sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips32.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips32.s`
This is a compatibility-negative test: under `-mcpu=mips3`, newer MIPS32 operand forms must still fail even if the mnemonic exists. It specifically pins pre-MIPS32 restrictions on `sync`’s `stype` and CP0/CP2 selector operands, so its integration role is operand-semantic gating rather than mnemonic recognition; risk is narrow but important because these failures depend on ISA version, not parsing.
