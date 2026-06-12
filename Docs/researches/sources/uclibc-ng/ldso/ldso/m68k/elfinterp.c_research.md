# Research: sources/uclibc-ng/ldso/ldso/m68k/elfinterp.c

## Purpose
Implements m68k-specific dynamic relocation and lazy symbol resolution for uClibc-ng ldso.

## Important APIs and Data Structures
Exports `_dl_linux_resolver`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information; uses internal _dl_parse`, `_dl_do_reloc`, `and _dl_do_lazy_reloc. It operates on struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, ELF relocation records, symbol tables, and string tables.

## Control Flow
Lazy PLT calls enter `_dl_linux_resolver`, `which reads a relocation from DT_JMPREL`, `resolves the symbol in _dl_loaded_modules->symbol_scope`, `patches the GOT/PLT relocation address`, `and returns the function address. Eager relocation flows through _dl_parse into _dl_do_reloc`, `handling R_68K_NONE`, `absolute width relocations`, `PC-relative relocations`, `R_68K_GLOB_DAT`, `R_68K_JMP_SLOT`, `R_68K_COPY`, `and TLS forms R_68K_TLS_DTPMOD32`, `R_68K_TLS_DTPREL32`, `and R_68K_TLS_TPREL32. Lazy relocation handles R_68K_JMP_SLOT`.

## Dependencies
Depends on `ldso.h`, `_dl_find_hash`, `_dl_debug_lookup`, `_dl_memcpy`, `_dl_exit`, `_dl_dprintf`, `m68k relocation constants`, `and TLS helpers when USE_TLS` is enabled.

## Integration Points
Used by the generic relocation stage and by m68k `resolve.S`. Its relocation classification relies on `m68k/dl-sysdep.h`.

## Risks
PC-relative relocation arithmetic and narrow writes can overflow or truncate if inputs are invalid. COPY relocation requires a valid resolved symbol address and size. TLS paths are conditional and need separate coverage.

## Test and Build Signals
Exercise m68k DSOs with external function calls, global data references, PC-relative references, COPY relocations, and TLS variables. `LD_DEBUG=reloc,symbols` should show meaningful relocation diagnostics.
