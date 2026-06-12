# Research: sources/uclibc-ng/ldso/ldso/nds32/dl-sysdep.h

## Purpose
Defines NDS32 ELF machine constants, GOT setup, modulus helper, relocation classification, and loader address helpers.

## Important APIs and Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `do_rem`, `MAGIC1`, `ELF_TARGET`, `and elf_machine_type_class. Provides nds32_modulus`, `elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
`INIT_GOT` seeds the module pointer and resolver in GOT entries. Hash-table code can use `do_rem` through the local modulus helper. Generic loader setup calls address and relative relocation helpers.

## Dependencies
Depends on `<elf.h>`, `NDS32 relocation constants`, `_dl_linux_resolver`, and generic loader macros.

## Integration Points
Provides architecture behavior for dynamic parsing, symbol lookup classification, GOT setup, and relative relocation loops.

## Risks
The custom modulus helper affects hash behavior if used by generic symbol lookup. Misclassification of TLS descriptor or COPY relocations can affect resolution policy.

## Test and Build Signals
Build NDS32 ldso and run binaries with PLT calls, COPY relocations, relative relocations, and TLS descriptor usage.
