# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_plt.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_plt.s`
Purpose: validates that Hexagon PLT and GD_PLT relocation variants are lowered to direct branch-style edges in JITLink. `main` calls `helper@PLT` and `##helper@GDPLT`, with checks on both plain and extended call encodings.
