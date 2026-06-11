# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs64.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs64.s`
Purpose: `R_390_64` absolute relocation test via `.quad X`. `P` is an 8-byte data object checked to equal the supplied absolute symbol. Integration role: ensures 64-bit pointer writes are handled. Note: the file comments mention failure cases, but only the success run is visible here.
