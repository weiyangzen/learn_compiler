# Research: sources/uclibc-ng/ldso/ldso/aarch64/dl-sysdep.h

## Purpose
Defines AArch64 ELF relocation conventions and loader machine hooks.

## Important APIs/Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1 EM_AARCH64`, `ELF_TARGET`, `_dl_linux_resolver`, `elf_machine_type_class`, `elf_machine_load_address`, `elf_machine_dynamic`, `and elf_machine_relative`.

## Control Flow
`INIT_GOT` seeds GOT entries with resolver and module pointers. `elf_machine_type_class` classifies PLT/TLS/COPY relocations. Load-address helpers compute runtime base from `__ehdr_start` and `_DYNAMIC`. `elf_machine_relative` applies packed relative RELA relocations.

## Dependencies
Depends on `elf.h`, `link.h`, `_dl_linux_resolve`, `struct elf_resolve`, and TLS relocation constants.

## Integration Points
Used by common ldso startup and relocation code to validate AArch64 ELF files, initialize lazy binding, and apply fast relative relocations.

## Risks
Misclassifying TLS descriptor or copy relocations can produce incorrect symbol lookup scope. The relative relocation loop assumes a valid count and RELA table layout.

## Test/Build Signals
AArch64 loader tests should cover lazy binding, bind-now, copy relocations, TLS relocations, and relative relocation count handling.
