# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_global_absolute_def.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_global_absolute_def.s`
Purpose: helper providing a global absolute symbol `_AbsoluteSymDef = 0x01234567` and a data object `_GlobalAbsoluteSymDefValue` initialized from it. Integration role: used to prove global absolute definitions are visible cross-object. Risk: fixture only.
