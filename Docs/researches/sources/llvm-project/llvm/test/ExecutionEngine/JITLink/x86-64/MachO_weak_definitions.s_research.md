# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_weak_definitions.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_weak_definitions.s`
Purpose: Mach-O analogue of the ELF weak-definition agreement test. It weak-defines `ExtraDef`, exports `ExtraDefAddrInThisFile`, and anchors `ExtraDefAddrInExtraFile` from the companion object; check asserts the pointers match. Integration role: weak coalescing consistency on Mach-O. Risk: only address agreement, not chosen payload, is observed.
