# Research: sources/uclibc-ng/ldso/ldso/csky/dl-sysdep.h

## Purpose
Defines C-SKY loader ABI constants, GOT setup, page alignment values, relocation classification, and bootstrap load-address helpers.

## Important APIs/Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `MAGIC2`, `ELF_TARGET`, `PAGE_ALIGN`, `ADDR_ALIGN`, `OFFS_ALIGN`, `elf_machine_type_class`, `elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
GOT initialization installs module and resolver entries. Early load-address code compares PC-relative assembly addresses against GOT-derived symbol addresses. Relative relocation optimization writes `load_off + addend` for a run of Rela records.

## Dependencies
Depends on C-SKY ABI v1/v2 register conventions, `_dl_linux_resolve`, `R_CKCORE_*` relocations, and common ldso macros.

## Integration Points
Used by startup, fixup, loader mapping, and symbol lookup to specialize generic behavior for C-SKY.

## Risks
Several comments mark values or logic as needing modification, including page alignment and load-address handling. Hardcoded alignment masks must match the kernel memory model.

## Test/Build Signals
Build requires C-SKY ELF machine values and relocation constants. Runtime validation includes correct load-address computation when `AT_BASE` is missing and TLS relocation type classification when TLS is enabled.
