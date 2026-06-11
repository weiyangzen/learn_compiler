# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_disp20.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_disp20.s`
Purpose: analogous range test for `R_390_20` on `lg`. Valid maximum shown is `0x7FFFF`; larger values must fail. Integration role: covers split-field 20-bit displacement encoding. Risk is mostly fixup-range logic.
