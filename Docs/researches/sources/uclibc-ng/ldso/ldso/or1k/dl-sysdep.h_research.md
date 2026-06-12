# Research: sources/uclibc-ng/ldso/ldso/or1k/dl-sysdep.h

## Purpose
Defines or1k ELF machine constants, GOT initialization, relocation classification, and load-address helpers.

## Important APIs and Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `and elf_machine_type_class. Provides elf_machine_dynamic`, `elf_machine_load_address`, `elf_machine_relative`, and a GOT helper.

## Control Flow
`INIT_GOT` stores `_dl_linux_resolve` and the module pointer in GOT slots. Loader code calls helper routines to compute `_DYNAMIC`, load offset, and relative relocation updates.

## Dependencies
Depends on `<elf.h>`, or1k relocation constants, and generic loader relocation contracts.

## Integration Points
Used by generic ELF validation, relocation classification, GOT setup, and or1k `elfinterp.c`.

## Risks
The load-address helper relies on a special unrelocated first GOT entry. Wrong classification of TLS or COPY relocations changes symbol resolution behavior.

## Test and Build Signals
Build or1k ldso and run binaries with PLT calls, relative relocations, COPY relocations, and TLS relocations.
