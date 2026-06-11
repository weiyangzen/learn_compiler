# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/MachO_Thumb_Relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/MachO_Thumb_Relocations.s`
Purpose: Mach-O Thumb/ARM interworking stub test. It verifies that Thumb callers get Thumb-mode stubs, ARM callers get ARM-mode stubs, and thumb callees are referenced with low bit set while ARM callees are not. Integration role: interworking-correct stub synthesis and low-bit address semantics. Risk: exact stub opcodes are asserted.
