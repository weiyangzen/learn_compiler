# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_compact_unwind.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_compact_unwind.s`
Purpose: debug-log test for splitting `__LD,__compact_unwind`. The single `_main` with `.cfi_startproc/.cfi_endproc` is enough to make the section, and integration checks the compact-unwind splitter updates references to `_main`.
