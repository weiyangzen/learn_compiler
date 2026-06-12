# Research: sources/uclibc-ng/ldso/ldso/m68k/dl-sysdep.h

## Purpose
Defines m68k ELF loader machine parameters, GOT initialization, relocation classification, and helper routines used during bootstrap and normal relocation.

## Important APIs and Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `elf_machine_type_class`, `PCREL_OP`, `and DL_UPDATE_LOADADDR_HDR. Inline helpers include elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
`INIT_GOT` stores the module pointer and `_dl_linux_resolve` resolver address in the GOT. Loader setup uses `elf_machine_dynamic` and `elf_machine_load_address` to compute relocation bases. `elf_machine_relative` applies relative relocations during optimized relocation passes.

## Dependencies
Depends on `<elf.h>`, m68k relocation constants such as `R_68K_JMP_SLOT` and `R_68K_COPY`, and the resolver symbol declared as `_dl_linux_resolver`.

## Integration Points
Consumed by generic loader code for ELF machine validation, dynamic-section address calculation, symbol lookup classification, and relative relocation loops.

## Risks
The m68k PC-relative assembly differs by compiler mode and must remain correct for loader self-relocation. Wrong type classification affects symbol lookup semantics, especially PLT and COPY relocations.

## Test and Build Signals
Build should validate inline assembly and relocation macros for m68k. Runtime signals include correct loader load-address calculation and successful resolution of PLT, COPY, and relative relocations.
