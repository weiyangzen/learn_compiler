# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_absolute_relocations_32.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_absolute_relocations_32.s`
Purpose: 32-bit absolute relocation checks on i386 instructions. `foo` and `bar` load `external_data` and `external_data + 4000` into `%eax`, and checks decode those immediates. Integration role: baseline absolute instruction fixup support on ELF/i386. Risk is narrow.
