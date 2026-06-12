# Research: sources/uclibc-ng/ldso/ldso/dl-debug.c

## Purpose
Provides optional debug and prelink tracing helpers for symbol and relocation diagnostics in the dynamic loader.

## Important APIs/Data Structures
Defines `debug_sym`, `debug_reloc`, `and _dl_debug_lookup when relevant support macros are enabled; otherwise macros collapse to no-ops. Uses ElfW(Sym)`, `ELF_RELOC`, `struct elf_resolve`, `struct symbol_ref`, `and debug globals such as _dl_debug_symbols`, `_dl_debug_reloc`, `_dl_trace_prelink`, `and _dl_debug_file`.

## Control Flow
Relocation interpreters call `debug_sym` and `debug_reloc` before applying records. Prelink tracing optionally compares normal lookup results with requested values and prints lookup/conflict records.

## Dependencies
Depends on `_dl_dprintf`, `_dl_find_hash`, relocation macros, and debug/prelink feature macros.

## Integration Points
Included into architecture relocation interpreter builds through `ldso.h`/debug macro use. It is diagnostic-only and should not change relocation results.

## Risks
Formatting assumes `%x`-sized diagnostic values. Prelink debug code performs additional lookups and must not perturb normal symbol resolution state.

## Test/Build Signals
Build with and without `__SUPPORT_LD_DEBUG__` and `__LDSO_PRELINK_SUPPORT__`. Runtime signal is meaningful relocation/symbol trace output under ldso debug settings.
