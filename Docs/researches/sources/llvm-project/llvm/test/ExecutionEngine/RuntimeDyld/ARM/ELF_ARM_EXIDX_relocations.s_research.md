# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/ELF_ARM_EXIDX_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/ELF_ARM_EXIDX_relocations.s`
Purpose: tests `.ARM.exidx` generation/fixup for ARM EHABI unwind tables. Function `g` is bracketed by `.fnstart/.fnend`, and checks assert exidx word 0 equals the function-prel31 delta while word 1 contains compact unwind opcodes. Integration role: exception index relocation handling. Risk: narrow but important for unwinding.
