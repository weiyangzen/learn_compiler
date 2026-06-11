# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_GOTAndStubsOptimization.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_GOTAndStubsOptimization.s`
Purpose: Mach-O version of GOT/stub bypass optimization. `bypass_stub` calls helper `bypass_got`, and checks require both the call and helper GOT load to be rewritten to direct in-range references to `bypass_got` and `_x`. Dependencies include the helper object and slab allocation. Integration role: post-allocation optimization for Mach-O stubs/GOT. Risk: exact opcodes and in-range layout assumptions are central.
