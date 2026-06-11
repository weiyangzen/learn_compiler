# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc.s`
Purpose: “just link” coverage for generated `R_390_PC16/32/64` from `.short/.long/.quad main-.` in `.rodata`. `main` is trivial; no explicit checks beyond successful linking. Integration role: sanity coverage for PC-relative data relocations. Risk: values are not asserted.
