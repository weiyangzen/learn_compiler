# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_compound.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_compound.s`
Purpose: tests relocation pairs for compound compare-and-jump instructions. `main` emits extended compare/jump forms targeting `helper`, and checks validate `R_HEX_B32_PCREL_X + R_HEX_B9_PCREL_X` bit placement.
