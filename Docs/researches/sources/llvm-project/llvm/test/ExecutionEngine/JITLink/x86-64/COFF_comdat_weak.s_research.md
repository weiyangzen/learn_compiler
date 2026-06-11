# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_comdat_weak.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_comdat_weak.s`
Purpose: checks that a COMDAT `select-any` function section exports `func` as a weak graph symbol. `func` lives in a discardable `.text` COMDAT section, and `FileCheck` inspects the linker’s symbol creation trace. Integration role: covers COFF COMDAT/linkage mapping. Risk: no duplicate-resolution behavior here, only initial export strength.
