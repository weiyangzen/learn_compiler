# Research: sources/uclibc-ng/ldso/ldso/sh/dl-sysdep.h

## Purpose
Defines SH ELF machine parameters, GOT initialization, relocation classification, arithmetic helpers, unaligned-copy support, and address helpers.

## Important APIs and Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `do_rem`, `and COPY_UNALIGNED_WORD. Provides _dl_urem`, `elf_machine_type_class`, `elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
`INIT_GOT` installs the module pointer and `_dl_linux_resolve` in GOT entries. Generic loader code uses `_dl_urem` through `do_rem` for division-free remainder operations, and uses machine helpers for dynamic address discovery and relative relocations.

## Dependencies
Depends on `<elf.h>`, `SH relocation constants`, `_dl_linux_resolver`, inline assembly for arithmetic/address discovery, and generic loader contracts.

## Integration Points
Supplies SH behavior to generic ELF validation, GOT setup, symbol lookup classification, hash support, and relocation loops.

## Risks
Custom remainder code and unaligned word copying are easy to break with compiler or ABI changes. Incorrect GOT setup prevents lazy binding from reaching the resolver.

## Test and Build Signals
Build SH ldso and run programs using PLT calls, relative relocations, COPY-style data movement if present, and symbol lookup paths that exercise `do_rem`.
