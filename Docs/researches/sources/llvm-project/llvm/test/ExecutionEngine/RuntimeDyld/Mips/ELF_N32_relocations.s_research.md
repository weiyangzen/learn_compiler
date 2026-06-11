# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_N32_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_N32_relocations.s`
Purpose: N32 variant of the previous MIPS PIC suite. It keeps the same `%got_page`, `%got_ofst`, `%got_disp`, and `%call16` checks but with 32-bit GOT entry sizing expectations. Integration role: ABI-specific relocation/layout differences for N32. Study note: comments explicitly call out 4-byte GOT entries versus 8-byte in N64.
