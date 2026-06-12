# Research: sources/uclibc-ng/ldso/ldso/metag/dl-sysdep.h

## Purpose
Defines Meta ELF machine parameters, GOT setup, load-address helpers, relocation classification, segment hooks, and file-read customization for ldso.

## Important APIs and Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `GOT_REG_OFFSET`, `MAGIC1`, `ELF_TARGET`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `elf_machine_type_class`, `DL_BOOT_COMPUTE_GOT`, `DL_MALLOC_ALIGN`, `HAVE_DL_INLINES_H`, `DL_IS_SPECIAL_SEGMENT`, `DL_MAP_SEGMENT`, `DL_CHECK_LIB_TYPE`, `and _DL_PREAD. Inline helpers include elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
`INIT_GOT` seeds the GOT with the module and `_dl_linux_resolve`. Dynamic-loader bootstrap computes the GOT through `DL_BOOT_COMPUTE_GOT`, then uses load-address and relative-relocation helpers. Segment mapping flows through Meta inline helpers selected by the macros.

## Dependencies
Depends on `<elf.h>`, `Meta relocation constants`, `_dl_linux_resolver`, `_dl_pread`, `and the inline helper file enabled by HAVE_DL_INLINES_H`.

## Integration Points
Connects Meta-specific ABI behavior to generic ELF validation, GOT setup, relocation classification, loader allocation alignment, and segment mapping.

## Risks
The ABI v1 GOT register offset adjustment is fragile. Misclassifying TLS, PLT, or COPY relocations changes symbol lookup behavior. Segment hooks can affect every mapped DSO.

## Test and Build Signals
Build the Meta dynamic loader and run programs using PLT calls, COPY relocations, TLS relocations, and varied PT_LOAD segment layouts. File loading should exercise `_DL_PREAD`.
