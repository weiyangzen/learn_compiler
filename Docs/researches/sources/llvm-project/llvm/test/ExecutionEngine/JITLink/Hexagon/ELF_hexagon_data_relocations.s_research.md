# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_data_relocations.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_data_relocations.s`
Purpose: data relocation smoke test for `R_HEX_32`. The only interesting payload is `ptr_to_fn: .word target_fn`, so integration value is confirming pointer relocation in `.data` rather than instruction fixups.
