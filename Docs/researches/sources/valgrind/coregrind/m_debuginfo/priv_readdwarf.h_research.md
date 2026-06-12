# Research: sources/valgrind/coregrind/m_debuginfo/priv_readdwarf.h

## Purpose

`priv_readdwarf.h` declares the legacy DWARF line and call-frame reader interface. It exposes entry points for DWARF2/3-style line information, old DWARF1 line information, and DWARF3-compatible CFI from `.eh_frame` or `.debug_frame`.

## Important APIs/data structures

- `ML_(read_debuginfo_dwarf3)` reads DWARF line information from `.debug_info`, `.debug_types`, `.debug_abbrev`, `.debug_line`, `.debug_str`, alternate `.debug_str`, and `.debug_line_str` slices.
- `ML_(read_debuginfo_dwarf1)` accepts raw DWARF1 debug and line buffers plus sizes.
- `ML_(read_callframe_info_dwarf3)` reads call-frame information into a `DebugInfo` from a frame-section slice, frame AVMA, and `is_ehframe` discriminator.
- `DebugInfo` is the destination storage object, included abstractly through `pub_core_debuginfo.h`.
- `DiSlice` is the common section-reference type from `priv_image.h`.

## Control flow

Object readers locate debug sections and pass them as `DiSlice`s to these entry points. The DWARF line reader extracts compilation-unit metadata from `.debug_info`, finds line-table offsets in `.debug_line`, and records line rows in `DebugInfo`. The CFI reader traverses CIE/FDE records in a frame section and stores summarized unwind information. DWARF1 is exposed for compatibility, although the implementation in the listed `readdwarf.c` is disabled with `#if 0`.

## Dependencies

This header depends on `pub_core_debuginfo.h` for `DebugInfo` and `priv_image.h` for `DiSlice`. The implementations in `readdwarf.c` further depend on storage, type, DWARF-expression, xarray, options, assertions, and cursor APIs.

## Integration points

`priv_readelf.h`'s ELF debug loader is the natural caller after it discovers DWARF sections. `priv_storage.h` provides the add/search/canonicalization APIs that receive the parsed symbols, line rows, and CFI summaries. `priv_readdwarf3.h` is a newer DIE/type/variable reader with broader section coverage; this header remains focused on line info and CFI.

## Risks

- The function name `read_debuginfo_dwarf3` is historical; the implementation supports DWARF2 through DWARF5 line tables but only a subset of all DWARF debug information.
- Callers must pass valid slices and correct section pairing, especially for alternate string sections.
- `read_callframe_info_dwarf3` behaves differently for `.eh_frame` and `.debug_frame`; an incorrect `is_ehframe` flag affects CIE identification and address encoding.
- DWARF1's declaration may suggest support even though the implementation in the scoped file is disabled.

## Test/build signals

Build signals are successful inclusion from format readers on supported OSes. Runtime signals include populated line tables, correct stack unwinding through `.eh_frame`, no duplicate CFI when both `.eh_frame` and `.debug_frame` are read, and graceful warnings for malformed DWARF sections.
