# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_common_symbol_x_multiple_defs.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_common_symbol_x_multiple_defs.s`
Purpose: verifies common symbol coalescing and strong-definition override in Mach-O JITLink. It links `_main` against helper objects containing common or strong `_x`, checks that multiple common defs do not error, and then asserts strong `_x` wins with value `42`. Study note: important for Mach-O symbol-resolution policy, not just relocation correctness.
