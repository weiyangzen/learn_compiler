# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth_noalloc_sections.yaml

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth_noalloc_sections.yaml`
Purpose: negative test that ptrauth edges in noalloc sections are not lowered into signing code. The YAML Mach-O puts an authenticated pointer relocation in `__DWARF,__debug_stuff`, and integration expects an `unsupported edge kind Pointer64Authenticated` error instead of unsafe linker-memory mutation. Study note: this guards a correctness/safety boundary in in-process JITs.
