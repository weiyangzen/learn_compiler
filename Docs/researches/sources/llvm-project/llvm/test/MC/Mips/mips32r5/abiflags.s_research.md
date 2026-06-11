# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r5/abiflags.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/abiflags.s`
ABI-flags emission test for `-mcpu=mips32r5`, with expected assembly directives `.module fp=32` and `.set fp=64` and a raw `.MIPS.abiflags` payload beginning `00002005...`. It integrates assembler CPU selection with ELF metadata encoding and is brittle by design on exact section bytes.
