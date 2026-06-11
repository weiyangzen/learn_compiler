# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs8.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs8.s`
Purpose: success/failure coverage for `R_390_8`. `P` is padded to 8 bytes with the last byte relocated to `X`; error path checks range rejection at `0x100`. Integration role: validates the smallest absolute fixup class and its bounds checking. Risk: only data-form relocation is covered.
