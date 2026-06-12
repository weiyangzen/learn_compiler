# Research: sources/uclibc-ng/ldso/ldso/metag/elfinterp.c

## Purpose
Implements Meta-specific relocation interpretation and lazy binding for the dynamic loader.

## Important APIs and Data Structures
Key routines are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. It includes unaligned relocation access helpers and operates on struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, ELF symbols, and RELA records.

## Control Flow
Lazy PLT resolution indexes `DT_JMPREL`, `resolves the symbol through _dl_find_hash`, `writes the resolved address`, `and returns it. Eager relocation iterates relocation records and handles R_METAG_NONE`, `R_METAG_GLOB_DAT`, `R_METAG_JMP_SLOT`, `R_METAG_ADDR32`, `R_METAG_COPY`, `R_METAG_RELATIVE`, `and TLS relocations R_METAG_TLS_DTPMOD`, `R_METAG_TLS_DTPOFF`, `and R_METAG_TLS_TPOFF`.

## Dependencies
Depends on `ldso.h`, `Meta relocation constants`, `unaligned read/write behavior`, `_dl_find_hash`, `_dl_debug_lookup`, `_dl_memcpy`, `_dl_exit`, and TLS helpers when enabled.

## Integration Points
Called by generic relocation phases and by `metag/resolve.S`. Classification comes from `metag/dl-sysdep.h`.

## Risks
Unaligned relocation writes are architecture-sensitive. TLS handling must distinguish anonymous TLS from resolved TLS modules. Unsupported relocation types abort loading.

## Test and Build Signals
Run Meta binaries that use global data, PLT calls, COPY relocations, relative relocations, and TLS variables. Debug relocation output is useful for confirming patched addresses.
