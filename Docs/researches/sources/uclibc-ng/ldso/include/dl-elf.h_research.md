# Research: sources/uclibc-ng/ldso/include/dl-elf.h

## Purpose
Defines ELF relocation and dynamic-section helpers for the uClibc-ng dynamic loader.

## Important APIs/Data Structures
Declares loader entry points such as `_dl_parse_lazy_relocation_information`, `_dl_parse_relocation_information`, `_dl_load_shared_library`, `_dl_load_elf_shared_library`, `_dl_linux_resolve`, `_dl_fixup`, `and _dl_protect_relro. Defines ELF_RELOC`, `relocation dynamic tags`, `DYNAMIC_SIZE`, `GNU hash/prelink indexes`, `and relocation type class flags. Provides inline __dl_parse_dynamic_info`.

## Control Flow
The inline dynamic parser walks `ElfW(Dyn)` entries until `DT_NULL`, fills the `dynamic_info` array, recognizes bind-now/textrel/runpath/prelink/GNU-hash metadata, invokes `ARCH_DYNAMIC_INFO` for processor tags, then relocates pointer-valued dynamic entries by `DL_RELOC_ADDR`.

## Dependencies
Depends on `features.h`, `bits/wordsize.h`, `dl-string.h`, `elf.h`, `link.h`, `dl-defs.h`, `and dlfcn.h. Architecture headers control whether REL or RELA is used through ELF_USES_RELOCA`.

## Integration Points
Used by generic loader mapping and by architecture `elfinterp.c` files for relocation table parsing. Its `dynamic_info` indexes are stored in `struct elf_resolve`.

## Risks
Index arithmetic for OS/GNU/prelink/arch dynamic entries must stay aligned with `DYNAMIC_SIZE`. Incorrect pointer adjustment can corrupt symbol tables, relocation tables, GOT addresses, or runpath data.

## Test/Build Signals
Tests should load DSOs using REL and RELA architectures, GNU hash, RUNPATH/RPATH precedence, bind-now flags, RELRO, and prelink/cache variants where configured.
