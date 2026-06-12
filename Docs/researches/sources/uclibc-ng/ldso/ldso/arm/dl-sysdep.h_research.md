# Research: sources/uclibc-ng/ldso/ldso/arm/dl-sysdep.h

## Purpose
Defines ARM loader machine hooks, ELF relocation classing, GOT setup, early arithmetic, and FDPIC overrides.

## Important APIs/Data Structures
Defines `INIT_GOT`, `arm_modulus`, `do_rem`, `do_div_10`, `MAGIC1 EM_ARM`, `ELF_TARGET`, `_dl_linux_resolver`, `elf_machine_type_class`, `elf_machine_load_address`, `elf_machine_dynamic`, `elf_machine_relative`, `and DL_MALLOC_ALIGN` for EABI.

## Control Flow
For non-FDPIC, load address is computed from `__ehdr_start` and `_DYNAMIC`, and relative relocations add the load offset. FDPIC mode enables bootstrap relocations, overrides library type checks, includes shared FDPIC sysdep definitions, and uses `DL_RELOC_ADDR`.

## Dependencies
Depends on `elf.h`, `_dl_linux_resolve`, `struct elf_resolve`, `ARM relocation constants`, `FDPIC headers when __FDPIC__`, and EABI macros.

## Integration Points
Used by generic loader code for ARM ELF validation, lazy binding GOT setup, relocation classing, early number formatting, and allocation alignment.

## Risks
The software modulo helper exists to avoid unavailable division support during early loader execution. FDPIC and non-FDPIC paths have different load-address semantics and must not be mixed.

## Test/Build Signals
ARM cross-builds should cover EABI, Thumb, FDPIC, and non-FDPIC. Runtime tests should include lazy binding, TLS relocation, and relative relocation processing.
