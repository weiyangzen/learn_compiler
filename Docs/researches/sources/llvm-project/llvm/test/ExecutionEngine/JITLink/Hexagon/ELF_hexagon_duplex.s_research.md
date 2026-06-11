# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_duplex.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_duplex.s`
Purpose: exercises duplex-instruction relocation masks, especially special `isDuplex()` handling. `main` uses a duplex jump to `helper`, and `helper` uses a duplex add with `##data_sym`; integration covers both PC-relative and absolute extender paths.
