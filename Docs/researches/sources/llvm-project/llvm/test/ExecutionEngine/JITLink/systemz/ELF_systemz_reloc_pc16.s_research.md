# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc16.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc16.s`
Purpose: boundary test for `R_390_PC16` and `R_390_PC16DBL`. `test_pc16` and `test_pc16dbl` are raw storage slots with explicit `.reloc` expressions against `.-OFFSET`; valid `OFFSET=0x8000`, invalid `0xFFFF` and `0x8001`. Integration role: checks signed delta range handling and DBL encoding expectations. Study note: `test_pc16dbl` doubles the symbolic delta in the expression to land on the encoded halfword value.
