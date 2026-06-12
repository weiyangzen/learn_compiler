# Research: sources/uclibc-ng/ldso/ldso/or1k/elfinterp.c

## Purpose
Implements OpenRISC/or1k relocation processing and lazy function binding.

## Important APIs and Data Structures
Key routines are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information`. It uses loader object records, symbol tables, string tables, and ELF RELA entries.

## Control Flow
Lazy binding resolves a `DT_JMPREL entry and patches the target slot. Eager relocation handles R_OR1K_NONE`, `8/16/32-bit absolute and PC-relative relocations`, `R_OR1K_INSN_REL_26`, `R_OR1K_GLOB_DAT`, `R_OR1K_JMP_SLOT`, `R_OR1K_RELATIVE`, `R_OR1K_COPY`, `and TLS relocations R_OR1K_TLS_DTPMOD`, `R_OR1K_TLS_DTPOFF`, `and R_OR1K_TLS_TPOFF`.

## Dependencies
Depends on `ldso.h`, `or1k relocation constants`, `_dl_find_hash`, `_dl_debug_lookup`, `_dl_memcpy`, `_dl_exit`, and TLS helpers when enabled.

## Integration Points
Called from generic relocation code and `or1k/resolve.S`. Relocation type classes come from `or1k/dl-sysdep.h`.

## Risks
Instruction-relative relocation handling must respect or1k branch encoding. TLS and COPY relocations rely on correct symbol metadata. Unsupported types terminate loading.

## Test and Build Signals
Run or1k programs using external calls, data relocations of multiple widths, branch relocations, COPY relocations, and TLS.
