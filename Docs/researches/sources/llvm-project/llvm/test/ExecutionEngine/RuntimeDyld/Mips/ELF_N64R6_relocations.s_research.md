# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_N64R6_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_N64R6_relocations.s`
Purpose: MIPS64R6 relocation test focused on newer PC-relative instruction forms: `R_MIPS_PC18_S3`, `PC19_S2`, `PC21_S2`, `PC26_S2`, `PCHI16`, and `PCLO16`. Function `bar` is just a relocation carrier. Integration role: instruction-encoding support for R6-specific branch/address forms. Risk: narrow but ABI/ISA-version specific.
