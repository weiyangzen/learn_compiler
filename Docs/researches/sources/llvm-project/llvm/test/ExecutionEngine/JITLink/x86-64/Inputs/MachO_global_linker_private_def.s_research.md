# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_global_linker_private_def.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_global_linker_private_def.s`
Purpose: helper defining a global symbol `l_foo` with the Mach-O linker-private prefix. Integration role: proves global linker-private names remain externally resolvable. Study note: the prefix alone does not imply local scope.
