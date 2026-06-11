# Research: sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-ptrauth.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-ptrauth.s`
Purpose: exercises pointer-authenticated absolute relocations in data plus parser errors for `@AUTH(...)`. Important symbols/configuration are keys `ia/ib/da/db`, 16-bit discriminator, optional `addr` diversity bit, and emitted `R_AARCH64_AUTH_ABS64`; integration is ELF relocation + payload-bit encoding, with risk around expression scoping and auth metadata packing.
