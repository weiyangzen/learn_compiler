# Research: sources/uclibc-ng/ldso/ldso/mips/elfinterp.c

## Purpose
Implements MIPS runtime symbol resolution, normal relocation handling, PLT relocation, and global GOT relocation.

## Important APIs and Data Structures
Key APIs are `__dl_runtime_resolve`, `__dl_runtime_pltresolve`, `_dl_parse_lazy_relocation_information`, `_dl_parse_relocation_information`, `and _dl_perform_mips_global_got_relocations. It uses MIPS dynamic tags for GOT symbol index`, `local GOT count`, `symbol-table count`, `and PLTGOT`, `plus struct elf_resolve`, `struct dyn_elf`, ELF symbols, and relocation records.

## Control Flow
`__dl_runtime_resolve resolves GOT-based lazy calls using the caller GP to locate the GOT. __dl_runtime_pltresolve resolves PLT relocations. _dl_parse_relocation_information scans MIPS relocations and handles TLS module/offset relocations`, `R_MIPS_REL32`, `compound 64-bit relocation encodings`, `R_MIPS_JUMP_SLOT`, `R_MIPS_COPY`, `and R_MIPS_NONE. _dl_perform_mips_global_got_relocations` walks global GOT entries and resolves them eagerly or lazily depending on the loader mode.

## Dependencies
Depends on `ldso.h`, `MIPS-specific dynamic-info indexes from mips/dl-sysdep.h`, `_dl_find_hash`, `_dl_memcpy`, `_dl_exit`, `_dl_dprintf`, and TLS helpers when enabled.

## Integration Points
Called by generic relocation code and explicitly by `ldso.c` through `_dl_perform_mips_global_got_relocations`. Assembly entry points in `mips/resolve.S` call the C runtime resolver APIs.

## Risks
MIPS GOT relocation is unlike many other targets and depends on correct `DT_MIPS_*` metadata. Lazy/eager mode changes when GOT entries are resolved. TLS relocation handling must support both 32-bit and 64-bit variants.

## Test and Build Signals
Run MIPS programs with global data from DSOs, PLT calls, direct GOT references, COPY relocations, and TLS. Tests should include both lazy and `LD_BIND_NOW` modes.
