# Research: sources/uclibc-ng/ldso/ldso/kvx/dl-sysdep.h

## Purpose
Defines KVX loader ABI constants, relocation model, GOT setup, load-address helpers, and relocation type classification.

## Important APIs/Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `elf_machine_type_class`, `elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
GOT setup installs resolver and module entries. `elf_machine_dynamic` reads the first GOT entry via `@gotaddr`; load address subtracts the link-time `_DYNAMIC` from its runtime address. Relative relocation optimization walks `Elf64_Rela` records and writes `load_off + addend`.

## Dependencies
Depends on KVX ELF relocation constants, `_dl_linux_resolve`, `_GLOBAL_OFFSET_TABLE_`, and common loader macros.

## Integration Points
Used by startup, fixup, symbol lookup, and object validation for KVX builds.

## Risks
TLS relocation types are classified, but `dl-tlsdesc.S` marks TLS descriptor support as a skeleton. Copy relocation classification exists even though implementation must be checked in the KVX relocation interpreter outside this work item.

## Test/Build Signals
Runtime validation includes relative relocation batches, GOT resolver setup, and load-address detection. TLS builds should fail or be blocked until descriptor support is implemented.
