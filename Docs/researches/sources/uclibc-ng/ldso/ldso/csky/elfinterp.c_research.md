# Research: sources/uclibc-ng/ldso/ldso/csky/elfinterp.c

## Purpose
Implements C-SKY relocation interpretation, lazy PLT binding, ABI-v2 instruction relocations, copy relocations, and optional TLS relocations.

## Important APIs/Data Structures
Exports `_dl_linux_resolver`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. Uses ELF_RELOC`, `Elf32_Sym`, `struct symbol_ref`, `struct elf_resolve`, `and relocation types including R_CKCORE_ADDR32`, `GLOB_DAT`, `JUMP_SLOT`, `RELATIVE`, `COPY`, `ADDR_HI16`, `ADDR_LO16`, `PCREL_IMM26BY2`, and TLS relocations.

## Control Flow
The lazy resolver indexes the PLT relocation table, resolves the symbol in global scope, patches the relocation address, and returns the target. Eager relocation resolves symbols, tolerates weak or TLS unresolved cases, then patches data words, instruction halves, PC-relative encodings, copy data, or TLS module/offset values.

## Dependencies
Depends on `_dl_find_hash`, `_dl_memcpy`, `debug hooks`, `CHECK_STATIC_TLS`, C-SKY ABI macros, and common relocation parsing conventions.

## Integration Points
Called from common `_dl_fixup`; `resolve.S` calls `_dl_linux_resolver` for lazy binding.

## Risks
Some diagnostic strings contain numbered prefixes (`1can't`, `2can't`, `3can't). ABI-v2 PC-relative range checks are manual. TLS relocations require tls_tpnt` to be valid for the resolved symbol.

## Test/Build Signals
Runtime tests should include ABI-v2 high/low and PC-relative relocations, TLS model relocations, copy relocations, and lazy PLT calls.
