# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r2/abiflags.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/abiflags.s`
ABI-flags object test for `-mcpu=mips32r2`; compared with plain MIPS32 it also expects `.set fp=64` in assembly output and a different section payload (`00002002...`). Important configuration is the combination of `.module fp=32` and `.set fp=64`, which makes this a compact integration point between assembler state directives and ELF metadata emission.
