# Research: sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips5.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips5.s`
Negative test for MIPS5/paired-single features on `-mcpu=mips3` with a `mips64` triple; unlike the MIPS2 version, it omits MIPS3-valid 64-bit integer instructions and focuses on paired-single arithmetic/conversions, indexed FP memory, conditional moves, and nonzero `fcc`. It depends on `.set noat`, `not llvm-mc`, and `FileCheck` line-local diagnostics, and it helps separate “MIPS3 core is fine” from “MIPS5 FP extensions are still off.”
