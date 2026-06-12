# Research: sources/uclibc-ng/ldso/ldso/cris/dl-sysdep.h

## Purpose
Defines CRIS loader ABI constants, GOT initialization, dynamic/load-address helpers, and relocation classification.

## Important APIs/Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `elf_machine_type_class`, `elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
The loader initializes GOT slots with module and resolver pointers. Startup computes `_DYNAMIC` and load address through CRIS GOT/PC-relative assembly. Relative relocation optimization walks `Elf32_Rela` records and writes `load_off + addend`.

## Dependencies
Depends on CRIS register/GOT conventions, `_dl_linux_resolve`, `R_CRIS_*` constants, and common loader macros.

## Integration Points
Used by startup, mapping, symbol lookup, and relocation fixup code to adapt generic ldso behavior to CRIS.

## Risks
The load-address computation intentionally forces a GOT entry for `_dl_start`; compiler or linker behavior changes could affect this early bootstrap path.

## Test/Build Signals
Build requires CRIS ELF constants and inline assembly support. Runtime validation is successful load-address detection and correct `JUMP_SLOT`/`GLOB_DAT` classification during symbol lookup.
