# Research: sources/valgrind/coregrind/m_debuginfo/priv_readdwarf3.h

## Purpose

`priv_readdwarf3.h` declares the newer DWARF3 reader entry point for variables and source-level types from `.debug_info` and related DWARF sections. Despite the name, the interface includes section inputs needed by newer DWARF versions and split/alternate debug data.

## Important APIs/data structures

- `ML_(new_dwarf3_reader)` is the single public function in this header.
- It accepts `DebugInfo* di` plus `DiSlice` arguments for `.debug_info`, `.debug_types`, `.debug_abbrev`, `.debug_line`, `.debug_str`, `.debug_ranges`, `.debug_rnglists`, `.debug_loclists`, `.debug_loc`, alternate `.debug_info`, alternate `.debug_abbrev`, alternate `.debug_line`, alternate `.debug_str`, `.debug_line_str`, `.debug_addr`, and `.debug_str_offsets`.
- `DebugInfo` is the storage destination for variables, types, guarded expressions, and related lookup metadata.
- `DiSlice` represents each discovered section independently, including absent sections via invalid slices.

## Control flow

The header does not implement parsing; it defines the handoff from object-format code to the DWARF DIE reader. The expected flow is that a format reader collects all available primary and alternate DWARF sections, constructs slices, and calls `ML_(new_dwarf3_reader)`. The implementation then resolves compile units, type units, string references, range/location lists, and address/string-offset tables into `DebugInfo` storage.

## Dependencies

This header depends on `pub_core_debuginfo.h` for the destination type and `priv_image.h` for section slices. The implementation is expected to integrate with `priv_storage.h`, `priv_tytypes.h`, `priv_d3basics.h`, and `priv_misc.h`, though those are not directly included here.

## Integration points

`priv_readelf.h`'s debug-section loader is the likely direct caller. `priv_storage.h` owns the target structures for `varinfo`, `admin_tyents`, and `admin_gexprs`; `priv_tytypes.h` defines the type entries the reader must create. The older `priv_readdwarf.h` line-reader entry point is complementary: it handles line tables and CFI while this reader handles DIE-derived types and variables.

## Risks

- The wide parameter list is order-sensitive; passing slices in the wrong slot can silently corrupt parsing.
- DWARF5 forms depend on `.debug_addr`, `.debug_str_offsets`, `.debug_rnglists`, and `.debug_loclists`; missing sections need robust invalid-slice handling.
- Alternate debug sections must be matched correctly to primary CUs, or references such as GNU alt strings and split-DWARF records will fail.
- The function name may hide that it must deal with DWARF4/5 constructs.

## Test/build signals

Useful signals include successful builds with the full debuginfo module, variable/type lookups from DWARF3/4/5 binaries, split-DWARF and alternate-debuginfo test objects, location/range-list coverage, and no leaks when `DebugInfo` teardown walks generated `TyEnt` and guarded-expression arrays.
