# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth_dependencies.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth_dependencies.s`
Purpose: dependency-tracking regression for ptrauth edges. `_main` is a data symbol containing `_foo@AUTH(...)`, and the debug-only ORC output must still show `_main` depending on `_foo` after edge lowering.
