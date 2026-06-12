# Research: sources/uclibc-ng/ldso/ldso/sparc/dl-sysdep.h

## Purpose
Defines SPARC machine-dependent dynamic-loader hooks: RELA use, GOT/PLT initialization, accepted ELF machine IDs, relocation type classification, load-address helpers, and relative relocation application.

## Important APIs/Data Structures
Important macros/functions are `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `elf_machine_type_class`, `ELF_MACHINE_PLTREL_OVERLAP`, `LOAD_PIC_REG`, `elf_machine_dynamic`, `elf_machine_load_address`, `elf_machine_relative`, `and sparc_mod`.

## Control Flow
At load time `INIT_GOT` writes SPARC PLT instructions and the module pointer. Common loader code calls `elf_machine_dynamic` and `elf_machine_load_address` during bootstrap, then uses `elf_machine_relative` to apply batches of relative RELA records.

## Dependencies
Depends on `<elf.h>`, `SPARC register conventions`, `_dl_linux_resolve`, `_GLOBAL_OFFSET_TABLE_`, `_DYNAMIC`, page-level relocation expectations, and SPARC relocation constants.

## Integration Points
Included by architecture-neutral ldso headers for SPARC. It provides the contracts consumed by startup, relocation parsing, and lazy-binding assembly.

## Risks
Inline assembly for PIC register loading and load-address computation is fragile. PLT/GOT instruction encodings must match `sparc/elfinterp.c`. The file declares overlapping PLTREL/RELA handling, so common relocation code must avoid double-processing.

## Test/Build Signals
SPARC cross-builds should validate inline assembly. Runtime signals include correct loader self-relocation, lazy binding, and relative relocation batches.
