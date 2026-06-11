# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_cond_branch.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_cond_branch.s`
Purpose: verifies extended conditional-branch relocation pairs. The important symbols are `main` and `helper`, with `jitlink-check` separately asserting extender bits and low branch bits for `R_HEX_B32_PCREL_X + R_HEX_B15_PCREL_X`.
