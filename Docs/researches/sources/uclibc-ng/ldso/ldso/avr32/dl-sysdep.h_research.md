# Research: sources/uclibc-ng/ldso/ldso/avr32/dl-sysdep.h

## Purpose
Defines AVR32 ELF loader machine hooks, dynamic-section extension handling, and GOT initialization.

## Important APIs/Data Structures
Defines `ELF_USES_RELOCA`, `ARCH_NUM`, `DT_AVR32_GOTSZ_IDX`, `ARCH_DYNAMIC_INFO`, `INIT_GOT`, `MAGIC1 EM_AVR32`, `ELF_TARGET`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `_dl_linux_resolver`, `elf_machine_type_class`, `DL_NO_COPY_RELOCS`, `elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
`ARCH_DYNAMIC_INFO` captures `DT_AVR32_GOTSZ`. `INIT_GOT` writes resolver/module entries and adjusts GOT entries by load address. Load-address helper computes runtime versus link-time `_dl_start`. Relative relocation iterates RELA entries and writes load offset plus addend.

## Dependencies
Depends on `elf.h`, `AVR32 relocation constants and dynamic tag DT_AVR32_GOTSZ`, `_dl_linux_resolve`, `_dl_start`, `and register r6` as GOT base.

## Integration Points
Used by generic ldso code to parse AVR32-specific dynamic entries, initialize lazy binding, and apply relative relocations.

## Risks
The `elf_machine_relative` loop increments `rpnt` before using `r_addend`, which should be reviewed against intended RELA semantics. GOT size metadata is required for correct bootstrap and library GOT adjustment.

## Test/Build Signals
AVR32 builds should verify dynamic tag indexing and GOT setup. Runtime tests should cover external calls, relative relocations, and DSOs with AVR32 GOT size metadata.
