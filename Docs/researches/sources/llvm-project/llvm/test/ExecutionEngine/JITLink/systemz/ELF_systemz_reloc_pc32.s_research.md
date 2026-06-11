# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc32.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc32.s`
Purpose: same pattern for `R_390_PC32` and `R_390_PC32DBL`. Valid boundary is `0x80000000`, larger values must fail. Integration role: verifies 32-bit delta bounds and DBL handling. Risk remains limited to storage-form relocation.
