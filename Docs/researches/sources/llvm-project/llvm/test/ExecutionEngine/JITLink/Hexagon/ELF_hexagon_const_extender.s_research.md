# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_const_extender.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_const_extender.s`
Purpose: focused test for constant extenders on extended calls and extended loads. `main` calls `##far_func` and loads `##far_data`; integration checks `B32_PCREL_X`, `B22_PCREL_X`, and `Word32_6_X` encoding across paired words.
