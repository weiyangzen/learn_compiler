# Research: sources/uclibc-ng/ldso/ldso/i386/dl-sysdep.h

## Purpose
Defines i386 loader ABI constants, GOT initialization, relocation classification, and load-address helpers.

## Important APIs/Data Structures
Defines `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `elf_machine_type_class`, `elf_machine_load_address`, `elf_machine_dynamic`, `and elf_machine_relative. Uses R_386_* relocation constants and _dl_linux_resolve`.

## Control Flow
GOT initialization stores resolver and module pointers. Load-address computation uses `__ehdr_start`; dynamic address computation subtracts that load base from `_DYNAMIC`. Relative relocation optimization walks `Elf32_Rel` entries and adds `load_off`.

## Dependencies
Depends on i386 ELF ABI, relocation constants, and common loader macros.

## Integration Points
Used by startup, relocation fixup, symbol lookup, and object validation for i386 builds.

## Risks
TLS relocation classification affects whether symbol lookup can resolve against PLT/copy-sensitive scopes. Incorrect load-address calculation would break all relocated dynamic pointers.

## Test/Build Signals
Runtime validation includes relative relocation batches, TLS relocations when enabled, and lazy PLT binding through initialized GOT slots.
