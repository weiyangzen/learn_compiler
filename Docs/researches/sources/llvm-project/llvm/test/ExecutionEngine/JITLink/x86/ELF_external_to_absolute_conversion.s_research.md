# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_external_to_absolute_conversion.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_external_to_absolute_conversion.s`
Purpose: 32-bit ELF regression test matching the x86-64 GOT-to-absolute conversion case. `main` computes GOT base via call/pop and references `_GLOBAL_OFFSET_TABLE_` plus `a@GOTOFF`; successful linking proves synthetic `_GLOBAL_OFFSET_TABLE_` became a local absolute without definition conflicts. Integration role: graph symbol normalization on ELF/i386. Risk: success-only but important for GOT-elision correctness.
