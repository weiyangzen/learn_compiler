# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_PC.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_PC.s`
Purpose: “link without failure” test for emitted `R_X86_64_PC8/16/32/64` in `.rodata` using `main-.`. Integration role: basic coverage for PC-relative data relocations of all widths. Risk: values are not asserted.
