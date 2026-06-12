# Research: sources/uclibc-ng/ldso/ldso/riscv64/dl-sysdep.h

## Purpose
Defines 64-bit RISC-V ELF machine parameters, GOT initialization, relocation classification, and address helpers.

## Important APIs and Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `ELF_MACHINE_JMP_SLOT`, `and elf_machine_type_class. Provides elf_machine_load_address`, `elf_machine_dynamic`, `and elf_machine_relative`.

## Control Flow
`INIT_GOT` stores `_dl_linux_resolve` and the module pointer in GOT slots. Generic loader code computes load/dynamic addresses and applies relative relocations through inline helpers.

## Dependencies
Depends on `<elf.h>`, `<link.h>`, `RISC-V relocation constants`, `_dl_linux_resolver`, `and __ehdr_start`.

## Integration Points
Used by generic ELF validation, symbol lookup classification, and riscv64 relocation processing.

## Risks
Word-size-specific TLS classification must select the 64-bit relocation forms. Incorrect load-address computation corrupts all relocation targets.

## Test and Build Signals
Build riscv64 ldso and run binaries using PLT calls, relative relocations, COPY relocations, and 64-bit TLS relocations.
