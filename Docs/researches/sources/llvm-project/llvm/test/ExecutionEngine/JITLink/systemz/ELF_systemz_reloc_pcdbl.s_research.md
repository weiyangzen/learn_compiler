# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pcdbl.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pcdbl.s`
Purpose: instruction-form coverage for `R_390_PC16DBL`, `R_390_PC12DBL`, and `R_390_PC24DBL` using `je` and `bprp` sequences with configurable gap sizes. Checks read the encoded branch fields and compare them to `(OFF >> 1)`. Integration role: verifies DBL-scaled PC-relative branch encoding across multiple field widths. Risk: relies on chosen `OFF*` values staying instruction-size compatible.
