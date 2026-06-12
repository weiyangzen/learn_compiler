# Research: sources/uclibc-ng/ldso/ldso/arc/dl-sysdep.h

## Purpose
Defines ARC ELF loader machine hooks, relocation classing, GOT setup, and early arithmetic helpers.

## Important APIs/Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `target MAGIC1/ELF_TARGET for ARCompact/ARCv2/ARCv3_32`, `_dl_linux_resolver`, `do_rem`, `elf_machine_type_class`, `elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
`INIT_GOT` derives the actual GOT base from PLT metadata and installs module/resolver entries. Load address is computed by comparing build-time and runtime addresses. Relative relocation iterates RELA entries and adds the load offset.

## Dependencies
Depends on `elf.h`, `ARC ISA macros such as __A7__ and __HS__`, `_dl_linux_resolve`, `_dl_start`, `_GLOBAL_OFFSET_TABLE_`, `and optional __udivmodsi4` for ARCompact modulo.

## Integration Points
Supplies generic ldso with ARC-specific ELF validation, symbol lookup classes, PLT/GOT lazy binding setup, and early printf arithmetic.

## Risks
PLT/GOT layout comments are contractual; linker ABI changes require coordinated updates. The `do_rem` inline assembly for `__A7__` is register-sensitive.

## Test/Build Signals
ARC builds for each supported ISA macro should pass. Runtime tests should cover lazy binding, TLS relocations, and relative relocation handling.
