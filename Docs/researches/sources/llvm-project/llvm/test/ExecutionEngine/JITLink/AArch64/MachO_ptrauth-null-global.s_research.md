# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth-null-global.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth-null-global.s`
Purpose: ensures ptrauth lowering preserves null weak-import pointers. `_p` is initialized from weak `_f@AUTH(...)`, and `_main` returns whether the pointer is non-null; correct behavior is zero. Risk: protects against signing passes turning null weak references into non-null junk.
