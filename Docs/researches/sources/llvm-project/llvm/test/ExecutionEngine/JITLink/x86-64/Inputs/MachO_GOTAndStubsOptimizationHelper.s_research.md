# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_GOTAndStubsOptimizationHelper.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_GOTAndStubsOptimizationHelper.s`
Purpose: helper Mach-O object with function `bypass_got` that loads `_x@GOTPCREL`. Integration role: used with the main optimization test to prove JITLink can bypass a GOT access when target and use are in range. Study note: the helper has only the one GOT-form access.
