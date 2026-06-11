# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_weak_definitions.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_weak_definitions.s`
Purpose: checks that two separately linked ELF objects agree on the chosen address for weak symbol `WeakDef`. This file provides a weak data definition, a global pointer `WeakDefAddrInThisFile`, and an anchor to `WeakDefAddrInExtraFile` from the extra object. Integration role: weak-definition coalescing consistency across files. Risk: only address equality is checked, not chosen contents.
