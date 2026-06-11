# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_pc_relative_relocations_32.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_pc_relative_relocations_32.s`
Purpose: i386 PC-relative relocation checks for both positive and negative/addended targets. `bar` calls `foo`, and `baz` calls `fooz+1`; checks compare decoded displacements to `foo - next_pc(bar)` and `fooz - next_pc(baz) + 1`. Integration role: validates addends and sign for `R_386_PC32`-style branches. Study note: `fooz+1` is the interesting edge case.
