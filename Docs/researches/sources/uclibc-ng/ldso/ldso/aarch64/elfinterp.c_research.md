# Research: sources/uclibc-ng/ldso/ldso/aarch64/elfinterp.c

## Purpose
Implements AArch64 ELF relocation interpretation and lazy resolver support.

## Important APIs/Data Structures
Defines `_dl_linux_resolver`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. Internal helpers include _dl_parse`, `_dl_do_reloc`, `and optional _dl_do_lazy_reloc. Handles AArch64 relocation types including ABS64`, `GLOB_DAT`, `JUMP_SLOT`, `RELATIVE`, `COPY`, `and TLS forms TLS_TPREL`, `TLSDESC`, `TLS_DTPMOD`, `and TLS_DTPREL`.

## Control Flow
Lazy resolution locates the PLT relocation, resolves the symbol with `_dl_find_hash`, patches the GOT entry unless debug no-fixups is set, and returns the target address. Full relocation iteration walks relocation entries, resolves symbols, applies type-specific writes or copies, and returns unresolved-symbol errors for non-weak failures.

## Dependencies
Depends on `ldso.h`, `_dl_find_hash`, `_dl_loaded_modules`, `debug globals`, `TLS helpers from dl-tls.h and tlsdeschtab.h`, and AArch64 relocation macros from ELF headers.

## Integration Points
Selected by the build through `LDSO_ELFINTERP="$(TARGET_ARCH)/elfinterp.c"`. It is the architecture-specific implementation behind generic relocation entry points declared in `dl-elf.h`.

## Risks
The file explicitly disables the lazy relocation path with `#undef __AARCH64_LAZY_RELOC_WORKS`, so lazy requests fall back to immediate relocation. TLS descriptor setup has static/dynamic fallback branches that must agree with `dl-tlsdesc.S`.

## Test/Build Signals
AArch64 tests should cover bind-now and lazy-binding modes, weak undefined symbols, copy relocations, and TLS descriptor/static TLS fallback cases.
