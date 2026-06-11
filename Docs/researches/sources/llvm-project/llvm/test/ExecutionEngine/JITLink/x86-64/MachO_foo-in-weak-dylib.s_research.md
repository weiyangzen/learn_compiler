# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_foo-in-weak-dylib.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_foo-in-weak-dylib.s`
Purpose: checks `-weak_library` handling for a universal dylib fixture. `_main` may tail-jump to `_foo`; linking succeeds when `_foo` comes from the weak-loaded fat dylib. Integration role: weak dylib import plus fat-binary slice selection. Risk: no explicit resolution-value check.
