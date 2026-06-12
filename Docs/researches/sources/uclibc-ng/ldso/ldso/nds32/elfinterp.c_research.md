# Research: sources/uclibc-ng/ldso/ldso/nds32/elfinterp.c

## Purpose
Implements NDS32 relocation interpretation, lazy PLT binding, COPY relocation, and TLS descriptor relocation.

## Important APIs and Data Structures
Key routines are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. It uses struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, `struct tlsdesc`, ELF symbols, and RELA records.

## Control Flow
Lazy resolution verifies jump relocation type, resolves the target symbol, patches the relocation, and returns the destination. Eager relocation handles `R_NDS32_NONE`, `R_NDS32_32`, `R_NDS32_GLOB_DAT`, `R_NDS32_JMP_SLOT`, `R_NDS32_32_RELA`, `R_NDS32_RELATIVE`, `R_NDS32_COPY`, `R_NDS32_TLS_TPOFF`, `and R_NDS32_TLS_DESC`. TLS descriptor relocation creates dynamic descriptor arguments and resolver pointers.

## Dependencies
Depends on `ldso.h`, `dl-tls.h`, `tlsdeschtab.h`, `_dl_make_tlsdesc_dynamic`, `_dl_find_hash`, `_dl_memcpy`, `_dl_exit`, and NDS32 relocation constants.

## Integration Points
Used by generic relocation code and NDS32 `resolve.S`; integrates with `dl-tlsdesc.S` for TLS descriptor runtime behavior.

## Risks
Unaligned relocation writes and TLS descriptor initialization are architecture-sensitive. Incorrect jump relocation validation can reject valid PLT entries or patch wrong addresses.

## Test and Build Signals
Run NDS32 programs using PLT calls, COPY relocations, relative relocations, static TLS, and TLS descriptors. Lazy binding and `LD_BIND_NOW` should both succeed.
