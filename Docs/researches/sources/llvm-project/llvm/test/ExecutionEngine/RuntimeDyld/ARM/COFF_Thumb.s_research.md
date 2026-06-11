# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/COFF_Thumb.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/COFF_Thumb.s`
Purpose: COFF/Thumb RuntimeDyld test covering MOV32T relocations, dllimport stubs, `ADDR32NB`, `SECTION`, `SECREL`, branch-to-thumb low-bit semantics, and data-symbol address formation. Important symbols are `function`, `main`, `__imp_ExitProcess`, `branch_to_thumb_func`, and `ref_to_data_symbol_addr`. Integration role: ARM/Thumb COFF relocation correctness, especially import stubs and thumb-bit handling. Risk: some branch relocation examples are commented out, so coverage is focused on remaining forms.
