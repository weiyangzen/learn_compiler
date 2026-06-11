# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs32.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs32.s`
Purpose: same pattern for `R_390_32`. `P` stores `.long X`, valid at `0x12345678` and failing beyond 32-bit range. Integration role: tests Pointer32 fixup emission and diagnostics. Risk is limited to absolute-data relocation, not instruction-form use.
