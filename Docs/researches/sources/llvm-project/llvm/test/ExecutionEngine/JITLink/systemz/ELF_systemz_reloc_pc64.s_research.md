# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc64.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc64.s`
Purpose: direct test of `R_390_PC64` in data. `test_pc64_foo` and `test_pc64_bar` are 8-byte slots relocated to `foo - self` / `bar - self` under slab allocation. Dependencies are absolute `foo`/`bar`. Integration role: ensures 64-bit PC-relative fixups use the fixup address as base.
