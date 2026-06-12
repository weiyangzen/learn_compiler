# Research: sources/uclibc-ng/ldso/ldso/riscv32/dl-sysdep.h

## Purpose
Defines 32-bit RISC-V ELF machine parameters, GOT initialization, relocation classification, and address helpers.

## Important APIs and Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `ELF_MACHINE_JMP_SLOT`, `and elf_machine_type_class. Provides elf_machine_load_address`, `elf_machine_dynamic`, `and elf_machine_relative`.

## Control Flow
`INIT_GOT` stores `_dl_linux_resolve` and the module pointer in GOT slots. The generic loader uses helper functions to compute load and dynamic addresses and apply relative relocations.

## Dependencies
Depends on `<elf.h>`, `<link.h>`, `RISC-V relocation constants`, `_dl_linux_resolver`, `and the hidden __ehdr_start` symbol for load-address calculation.

## Integration Points
Provides relocation classification for PLT, COPY, and TLS relocations to the generic symbol lookup and riscv32 `elfinterp.c`.

## Risks
Shared code paths mention both 32-bit and 64-bit TLS relocations, so word-size conditions must remain correct. Wrong load address from `__ehdr_start` corrupts all relocations.

## Test and Build Signals
Build riscv32 ldso and run binaries using PLT calls, relative relocations, COPY relocations, and 32-bit TLS relocations.
