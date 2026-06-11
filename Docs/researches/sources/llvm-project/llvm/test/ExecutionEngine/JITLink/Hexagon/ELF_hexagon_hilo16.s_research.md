# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_hilo16.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_hilo16.s`
Purpose: checks `R_HEX_HI16` and `R_HEX_LO16` encoding. `main` materializes `target` through `r0.h = #hi(target)` and `r0.l = #lo(target)`, and the checks inspect both low 14-bit and top 2-bit portions.
