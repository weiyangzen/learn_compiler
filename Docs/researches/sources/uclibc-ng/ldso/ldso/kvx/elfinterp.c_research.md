# Research: sources/uclibc-ng/ldso/ldso/kvx/elfinterp.c

## Purpose
Implements KVX-specific runtime symbol resolution and relocation application for the uClibc-ng dynamic loader. It is included by the generic loader through the architecture-selected `LDSO_ELFINTERP` path and supplies both eager relocation and lazy PLT relocation handlers.

## Important APIs and Data Structures
Key entry points are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. The code works over struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, `ELF relocation records`, `symbol tables`, `and string tables. With TLS enabled it includes dl-tls.h and tlsdeschtab.h` and uses TLS module/offset state from the resolved object.

## Control Flow
Lazy PLT stubs enter `_dl_linux_resolver`, `which indexes DT_JMPREL`, `extracts the target symbol`, `resolves it with _dl_find_hash`, `patches the relocation address`, `and returns the resolved function address. Normal relocation parsing iterates relocation entries in _dl_parse`, `derives relocation type and symbol index`, `and delegates to _dl_do_reloc or _dl_do_lazy_reloc. _dl_do_reloc handles R_KVX_NONE`, `R_KVX_GLOB_DAT`, `R_KVX_64`, `R_KVX_JMP_SLOT`, `R_KVX_COPY`, `and TLS relocations R_KVX_64_TPOFF`, `R_KVX_64_DTPMOD`, `and R_KVX_64_DTPOFF. Lazy relocation handles R_KVX_JMP_SLOT64`.

## Dependencies
Depends on loader globals and helpers from `ldso.h`, `including _dl_loaded_modules`, `_dl_find_hash`, `_dl_progname`, `_dl_dprintf`, `_dl_exit`, `_dl_debug_*`, `_dl_memcpy`, `and elf_machine_type_class. TLS paths depend on USE_TLS`, `CHECK_STATIC_TLS`, and TLS descriptor support.

## Integration Points
Called by the KVX assembly resolver veneer and by generic loader relocation phases. It integrates with global symbol scope for PLT resolution and with caller-provided scopes for load-time relocation.

## Risks
Relocation type coverage is architecture-specific; unsupported types terminate loading. TLS arithmetic uses KVX ABI constants and is sensitive to TCB layout. COPY relocations depend on symbol size correctness.

## Test and Build Signals
Build coverage requires compiling the KVX dynamic loader with and without TLS. Runtime signals include successful loading of DSOs using global data, PLT calls, COPY relocations, and KVX TLS models, plus negative tests for unsupported relocations.
