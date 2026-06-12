# Research: sources/uclibc-ng/ldso/ldso/xtensa/dl-sysdep.h

## Purpose
Defines Xtensa machine-dependent dynamic-loader hooks, including RELA use, Xtensa processor dynamic tags, GOT-location metadata, FDPIC integration, load-address helpers, type classification, and relative relocation application.

## Important APIs/Data Structures
Important definitions include `DT_XTENSA`, `xtensa_got_location`, `INIT_GOT`, `ARCH_NUM`, `ARCH_DYNAMIC_INFO`, `MAGIC1`, `ELF_TARGET`, `elf_machine_type_class`, `elf_machine_dynamic`, `DL_CHECK_LIB_TYPE`, `SEND_EARLY_STDERR`, `elf_machine_load_address`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `PERFORM_BOOTSTRAP_RELOC`, `and elf_machine_relative`.

## Control Flow
During dynamic-section parsing, `ARCH_DYNAMIC_INFO` records GOT-location offsets and sizes. `INIT_GOT` makes GOT pages writable/executable as needed and installs `_dl_linux_resolve`. Bootstrap helpers compute load address differently for FDPIC and non-FDPIC, then relative relocation walks RELA records through `DL_RELOC_ADDR` when required.

## Dependencies
Depends on `<elf.h>`, `<link.h>`, `Xtensa ABI/FDPIC macros`, `_dl_linux_resolve`, `_dl_mprotect`, `page size constants`, `_DYNAMIC`, and optional FD-PIC support headers.

## Integration Points
Used by common ldso architecture hooks for Xtensa, and coordinated with `xtensa/dl-startup.h`, `xtensa/resolve.S`, `xtensa/elfinterp.c`, `and xtensa/dl-inlines.h`.

## Risks
GOT-location metadata controls memory protection changes, so malformed or misparsed dynamic tags can break relocation or widen writable-executable ranges. FDPIC and non-FDPIC branches have different load-address types, increasing configuration coverage risk.

## Test/Build Signals
Build Xtensa non-FDPIC, FDPIC, MMU, and ABI variants where available. Runtime signals include successful self-relocation, lazy binding, GOT protection handling, and relative relocation.
