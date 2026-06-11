# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_linker_private_symbols.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_linker_private_symbols.s`
Purpose: checks cross-object resolution rules for linker-private-prefixed names. `_main` jumps to `l_foo`; link should succeed with the helper that exports global `l_foo` and fail with the helper that keeps it internal. Integration role: Mach-O symbol-visibility semantics independent of naming convention. Risk: binary success/failure only.
