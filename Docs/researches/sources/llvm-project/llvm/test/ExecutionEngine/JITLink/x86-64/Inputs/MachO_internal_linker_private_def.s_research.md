# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_internal_linker_private_def.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_internal_linker_private_def.s`
Purpose: helper defining non-global `l_foo`. Integration role: negative half of linker-private resolution tests, demonstrating that unexported linker-private symbols cannot satisfy external references. Risk: fixture only.
