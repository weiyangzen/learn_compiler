# Research: sources/uclibc-ng/ldso/ldso/nios2/dl-sysdep.h

## Purpose
Defines Nios II ELF machine parameters, GOT initialization, relocation classification, and address helpers.

## Important APIs and Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `and elf_machine_type_class. Provides elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
`INIT_GOT` writes `_dl_linux_resolve` and the module pointer into GOT slots. Loader setup uses helper functions to compute dynamic and load addresses and to apply relative relocations.

## Dependencies
Depends on `<elf.h>`, Nios II relocation constants such as `R_NIOS2_JUMP_SLOT`, TLS relocation constants, and `_dl_linux_resolver`.

## Integration Points
Consumed by generic loader code and Nios II `elfinterp.c` for relocation type class decisions.

## Risks
Wrong type classification can affect PLT, TLS, and COPY symbol lookup semantics. GOT initialization must match the assembly resolver expectations.

## Test and Build Signals
Build Nios II ldso and run binaries with PLT calls, COPY relocations, relative relocations, and TLS relocations where supported.
