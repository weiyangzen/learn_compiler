# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_local_absolute_def.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_local_absolute_def.s`
Purpose: helper defining local absolute `_AbsoluteSymDef = 0x89ABCDEF` and exporting `_LocalAbsoluteSymDefValue` initialized from it. Integration role: demonstrates local absolute definitions work internally without being globally visible. Study note: only the value-holding symbol is exported.
