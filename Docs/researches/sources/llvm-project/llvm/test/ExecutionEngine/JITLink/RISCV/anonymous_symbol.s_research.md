# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/anonymous_symbol.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/anonymous_symbol.s`
Purpose: debug-log regression showing anonymous ELF symbols created during object emission are still represented in the link graph. The `.cfi_*` directives force extra sections/symbols, and the test checks creation of a graph symbol for `.L0` alongside `main`.
