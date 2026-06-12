# Research: sources/valgrind/coregrind/m_debuginfo/readdwarf3.c

## Purpose
`readdwarf3.c` is Valgrind coregrind's DWARF2/3/4/5 `.debug_info` and `.debug_types` DIE-tree reader for Linux, Darwin, Solaris, and FreeBSD builds. It decodes compilation units, abbreviation tables, forms, ranges, location lists, line-file tables, type DIEs, variable DIEs, and inline-subroutine DIEs, then populates `DebugInfo` with type entities, variables, guarded location expressions, inline records, and resolved inline function names. The exported entry point is `ML_(new_dwarf3_reader)`.

## Important APIs/Data Structures
- `Cursor` wraps a bounded `DiSlice` plus the next image offset and a `barf` callback. The low-level readers (`get_UChar`, `get_ULEB128`, `get_AsciiZ`, `get_Initial_Length`, and related helpers) advance this cursor with bounds checks.
- `CUConst` carries per-compilation-unit constants and section slices: DWARF version/width, CU start and length, CU SVMA, abbrev state, `.debug_*` slices, DWARF5 base attributes (`DW_AT_addr_base`, `DW_AT_str_offsets_base`, `DW_AT_rnglists_base`, `DW_AT_loclists_base`), type-unit metadata, alternate-info state, and the shared signatured-type hash.
- `name_form`, `g_abbv`, and `abbv_state` cache parsed `.debug_abbrev` entries. `skip_szB` and `next_nf` let `skip_DIE` jump over fixed-size fields and only decode variable-size or sibling-relevant fields.
- `FormContents` represents a decoded DWARF form as either a scalar value (`szB > 0`) or a cursor-backed byte/string block (`szB <= 0`). `get_Form_contents` handles ordinary, GNU alternate, signature, DWARF5 indexed string/address/range/location, and block forms.
- `GExpr` payloads are guarded expressions built by `make_singleton_GX` for inline expressions and `make_general_GX` for location lists. `bias_GX` later applies `DebugInfo.text_debug_bias`.
- `AddrRange` plus `XArray`/`WordFM` storage represents CU/scope/inline ranges. `get_range_list` handles pre-DWARF5 `.debug_ranges` and DWARF5 `.debug_rnglists`.
- `TempVar` is a temporary variable record with name, type reference, location expression, frame-base expression, source position, DIE offset, abstract-origin link, and compact range representation.
- `D3VarParser`, `D3TypeParser`, and `D3InlParser` hold parsing state for variable scope ranges/frame bases, nested type parents/language, and inline sibling-skipping respectively.
- `TyEnt` values from `priv_tytypes.h` are populated for base, pointer/reference, enum, struct/union/class, field, array, bound, typedef/subrange, function, qualifier, void, unknown, atom, and indirection entities.

## Control Flow
`ML_(new_dwarf3_reader)` establishes a local longjmp recovery point, calls `new_dwarf3_reader_wrk`, reports `ML_(symerr)` on parse failure, and always calls `resolve_subprograms` afterward. `new_dwarf3_reader_wrk` optionally traces input sections, initializes variable/type/inline parser state based on `VG_(clo_read_var_info)` and `VG_(clo_read_inline_info)`, scans `.debug_types` first to build the type-signature table, then performs DIE-reading passes over primary `.debug_info`, `.debug_types`, and alternate `.debug_info`.

Each CU is parsed by `parse_CU_Header`, which validates the initial length, version, unit type, abbrev offset, and address size, then sets up or reuses an abbreviation cache. The recursive `read_DIE` decodes the DIE abbreviation code, computes a cooked DIE offset, dispatches the DIE to the type, variable, and inline parsers, restores/skips the cursor as needed, and either recurses into children, skips children through `DW_AT_sibling`, or consumes child terminators.

`parse_type_DIE` builds temporary `TyEnt` records and maintains a parent stack for nested enum atoms, struct/union fields, and array bounds. After all CUs are read, `dedup_types` sorts and commons equivalent `TyEnt`s, substitutes references away from `Te_INDIR`, and `resolve_variable_types` rewrites temporary variable type references to surviving type entities. `parse_var_DIE` tracks CU/subprogram/lexical-block ranges, captures frame bases, reads line tables through `read_filename_table`, and records interesting variables as `TempVar`s. The final variable pass resolves abstract origins, biases ranges/location expressions, and calls `ML_(addVar)` once per variable range. `parse_inl_DIE` collects `DW_TAG_inlined_subroutine` ranges through `ML_(addInlInfo)` and records subprogram name/reference DIEs through `ML_(addSubprogram)` for later resolution.

## Dependencies
This file depends on Valgrind core headers for image cursors/slices, debug-info storage, xarrays, word maps, hash tables, assertions, tracing, options, and minimal setjmp/longjmp. Private dependencies include `priv_misc.h`, `priv_image.h`, `priv_tytypes.h`, `priv_d3basics.h`, `priv_storage.h`, and `priv_readdwarf3.h`. It also depends on DWARF constants and pretty-printers such as `DW_TAG_*`, `DW_AT_*`, `DW_FORM_*`, `DW_RLE_*`, `DW_LLE_*`, `ML_(pp_DW_FORM)`, `ML_(pp_DW_TAG)`, and `ML_(pp_DW_AT)`.

Runtime behavior is gated by `VG_(clo_read_var_info)`, `VG_(clo_read_inline_info)`, `di->trace_symtab`, `VG_(clo_verbosity)`, and platform preprocessor guards. It assumes the object DWARF address size matches the host pointer size, and it uses Valgrind allocator wrappers (`ML_(dinfo_zalloc)`, `ML_(dinfo_free)`, `ML_(dinfo_realloc)`) for temporary and retained debug-info data.

## Integration Points
`ML_(new_dwarf3_reader)` is the module boundary used by the debuginfo loader after section discovery. It receives `DiSlice`s for `.debug_info`, `.debug_types`, `.debug_abbrev`, `.debug_line`, `.debug_str`, `.debug_ranges`, `.debug_rnglists`, `.debug_loclists`, `.debug_loc`, alternate debug sections, `.debug_line_str`, `.debug_addr`, and `.debug_str_offsets`.

Successful parsing stores type and expression ownership on `DebugInfo` (`di->admin_tyents`, `di->admin_gexprs`) and uses storage APIs to add variables, filenames/directories, strings, inline records, and subprogram records. Inline subroutine records initially reference subprogram DIE offsets; `resolve_subprograms` converts those references to function-name strings and releases `di->subtab`. The reader shares type offsets across `.debug_info`, `.debug_types`, and alternate `.debug_info` by "cooking" offsets with section-size biases, and it supports `DW_FORM_ref_sig8` through a signature-to-DIE hash built before main DIE parsing.

## Risks
- The parser deliberately assumes target address size equals host pointer size; cross-width debug data is rejected or would be misinterpreted if this invariant is weakened.
- Error handling uses one static global jump buffer and reason string, so the reader is not reentrant.
- `get_Form_contents` and `get_Form_szB` must stay exactly synchronized. `trace_DIE` verifies this only when tracing is active.
- Several behaviors are documented hacks for compiler output in the wild: missing CU SVMA defaults to zero, missing const/volatile target type means fake void, class types are treated like structs, incomplete or malformed variable/type DIEs may be ignored, and some struct sizes are guessed.
- String form validation often checks only the starting offset, not that the whole NUL-terminated string lies inside the referenced section.
- Range and location-list handling is sensitive to DWARF version and base attributes; missing DWARF5 `*_base` attributes cause hard failures for indexed forms.
- Type deduplication uses repeated whole-array commoning/substitution passes and binary-search lookups, with comments noting possible performance bottlenecks on large objects.
- `read_DIE` may read the same DIE multiple times through separate type, variable, and inline parsers, which the source comments identify as a performance cost.

## Test/Build Signals
The source is compiled only for `VGO_linux`, `VGO_darwin`, `VGO_solaris`, or `VGO_freebsd`; unsupported platforms exclude the whole file body. Build signals include successful compilation against the private debuginfo/type APIs and DWARF constant set, especially newer constants such as DWARF5 indexed forms, range/location-list entries, C23/C++23/Fortran23 language tags, and newer language IDs.

Runtime validation signals are successful Valgrind debuginfo loading with `--read-var-info=yes` and/or inline-info enabled, no `ML_(symerr)` from `d3rd_jmpbuf_reason`, populated variable/type/admin expression tables, and resolved inline function names. `--trace-symtab=yes` exercises tracing, abbreviation decoding, DIE skipping consistency checks, and prints `.debug_ranges`/`.debug_abbrev` details. Good regression coverage should include DWARF2/3/4 and DWARF5 objects, `.debug_types` with `DW_FORM_ref_sig8`, alternate debug files using GNU alt forms, DWARF5 `addrx`/`strx`/`rnglistx`/`loclistx`, inline subroutines with abstract origins, split or empty CUs, and optimized-out or abstract variables.
