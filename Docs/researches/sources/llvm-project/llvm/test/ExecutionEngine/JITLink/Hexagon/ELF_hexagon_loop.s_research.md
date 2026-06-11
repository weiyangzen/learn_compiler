# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_loop.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_loop.s`
Purpose: verifies hardware-loop relocation pairs. `main` encodes `loop0(loop_body, #10)`, and `jitlink-check` asserts the extender fields for `R_HEX_B32_PCREL_X + R_HEX_B7_PCREL_X`.
