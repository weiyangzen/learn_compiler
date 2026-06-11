# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_b22_pcrel.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_b22_pcrel.s`
Purpose: verifies Hexagon `R_HEX_B22_PCREL` call encoding. `main` calls `foo`, and checks inspect how the PC-relative delta is split across instruction bitfields. Study note: good minimal specimen for Hexagon’s non-contiguous fixup masks.
