# Research: sources/valgrind/coregrind/m_debuginfo/readmacho.c

## Purpose

`readmacho.c` is Valgrind coregrind's Mach-O debug-info reader for Darwin builds. It maps thin or fat Mach-O images, derives text/data mapping biases from load commands and Valgrind runtime mappings, reads `nlist` symbol tables, finds matching Apple `.dSYM` bundles, verifies UUID compatibility, and forwards Mach-O DWARF sections to Valgrind's DWARF readers.

The file is compiled only under `VGO_darwin`, with 32-bit and 64-bit Mach-O type aliases selected by `VG_WORDSIZE`.

## Important APIs and Data Structures

- `ML_(check_macho_and_get_rw_loads)(fd, rw_loads)` reads a Mach-O header and load commands from a file descriptor, validates thin/fat Mach-O identity, and counts writable load segments.
- `ML_(check_macho_and_get_rw_loads_from_memory)(buf, szB, rw_loads)` provides the same lightweight check for an in-memory buffer.
- `ML_(read_macho_debug_info)(DebugInfo*)` is the main reader. It loads the Mach-O image, fills `DebugInfo` section/bias metadata, reads symbols, and optionally reads dSYM DWARF.
- `map_image_aboard(DebugInfo*, filename, rx_map)` maps an image from a local file or, for newer Darwin dyld shared cache cases, from memory. It handles fat archives by selecting the slice matching the configured Valgrind architecture.
- `DiSlice` carries the backing `DiImage` plus the thin-image offset and size; `unmap_image` releases the backing image.
- `add_symbol`, `read_symtab`, `cmp_DiSym_by_start_then_name`, and `tidy_up_cand_syms` translate raw `struct nlist`/`nlist_64` entries into canonical `DiSym` candidates.
- `find_separate_debug_file` implements dSYM bundle path search.
- `getsectdata` locates a Mach-O section by segment and section names and returns a `DiSlice`.
- `check_uuid_matches` scans a candidate dSYM slice for the main image UUID.

## Control Flow

The lightweight check functions first recognise fat headers. Fat files are accepted conservatively with one RW load count. Thin images are checked against the expected Mach-O magic, then load commands are scanned by `count_rw_loads`. Writable segments with `initprot == 3` and nonzero file size are counted; on newer Darwin versions `__DATA_CONST` is ignored because comments say it often appears writable and can confuse symbol loading.

`ML_(read_macho_debug_info)` starts from accepted `DebugInfo` mappings and finds the first RX mapping plus, if present, the first RW mapping. For dyld shared cache memory reads, it uses the RX mapping and dyld cache slide. It maps the main image with `map_image_aboard`, which handles fat-archive CPU selection and validates that the selected thin slice is inside the backing image.

The first pass over Mach-O load commands records `LC_SYMTAB`, `LC_DYSYMTAB`, soname-like names from `LC_ID_DYLIB` or `LC_ID_DYLINKER`, the UUID from `LC_UUID`, and relevant segment commands. The segment logic fills `di->text_*` from `__TEXT`, `di->data_*` from `__DATA`, and `di->sdata_*` from `__DATA_DIRTY`; it also remembers `__DATA_CONST` and `__LINKEDIT` for Darwin 10.15+/dyld-cache offset corrections.

If a symbol table exists, the reader builds `DiCursor` views over symbols and strings. For normal files these cursors are file offsets inside the Mach-O slice. For dyld shared cache memory, symbol and string offsets are reconstructed from `__LINKEDIT` vmaddr, kernel slide, and load-command file offsets. Dynamic symbol tables read external definitions and local symbols; static binaries fall back to the single symbol table. Candidate symbols are sorted, clipped to avoid overlap, deduplicated, and passed to `ML_(addSym)`.

DWARF loading requires a UUID in the primary. If no UUID is found, the function succeeds after symbols. Otherwise it searches for a dSYM bundle path, maps it, and accepts it only if `check_uuid_matches` finds the same 16-byte UUID. If the dSYM is absent or stale, non-systemish libraries may trigger `/usr/bin/dsymutil` when `VG_(clo_dsymutil)` is enabled, followed by a second load and UUID check.

Once a valid dSYM is available, `getsectdata` extracts `__DWARF` sections such as `__debug_info`, `__debug_abbrev`, `__debug_line`, `__debug_str`, DWARF5 line/range/location/address/string-offset sections, and `__TEXT,__eh_frame` from the main image. The reader sends `.eh_frame` to `ML_(read_callframe_info_dwarf3)`, sends core line/info sections to `ML_(read_debuginfo_dwarf3)`, and optionally invokes `ML_(new_dwarf3_reader)` for variable and inline information.

## Dependencies

The file depends on Darwin Mach-O system headers `<mach-o/loader.h>`, `<mach-o/nlist.h>`, and `<mach-o/fat.h>`, plus Valgrind core helpers for images, cursors, debug-info storage, address-space management, options, and dyld-cache slide lookup.

It uses compile-time architecture macros to select fat-slice CPU types and Mach-O structure widths. It depends on Valgrind options `VG_(clo_verbosity)`, `VG_(clo_show_below_main)`, `VG_(clo_dsymutil)`, `VG_(clo_read_var_info)`, and `VG_(clo_read_inline_info)`.

DWARF integration is delegated to `priv_readdwarf.h` and `priv_readdwarf3.h`; symbol storage and CFI output are delegated to storage APIs such as `ML_(addStr)`, `ML_(addSym)`, and `ML_(read_callframe_info_dwarf3)`.

## Integration Points

The main integration object is `DebugInfo`. The reader fills soname, text/data/sdata SVMA and AVMA ranges, biases, debug biases, symbol records, and CFI/DWARF-derived data. It assumes the caller has already built `di->fsm.maps` and set `di->fsm.have_rx_map`.

Mach-O symbols integrate through `DiSym` and `ML_(addSym)`. Because Mach-O symbols only provide starts, `tidy_up_cand_syms` computes better sizes by sorting symbols and clipping overlaps before insertion.

dSYM integration follows Apple's bundle layout convention `<object>.dSYM/Contents/Resources/DWARF/<basename>` and bundle-parent variants. The UUID check is the gate that prevents stale dSYMs from feeding mismatched DWARF into the shared DWARF reader.

Dyld shared cache support integrates with `VG_(dyld_cache_get_slide)` and `DebugInfoMapping::from_memory`. The code treats some mapped memory ranges as a synthetic image, then reconstructs `__LINKEDIT` offsets manually.

## Risks

The Mach-O segment handling is explicitly documented as partly heuristic. Comments call out uncertainty around mapping Mach-O segments/sections to Valgrind's `text`, `data`, and `sdata` fields, especially for `__DATA_CONST`, `__DATA`, and `__DATA_DIRTY` sharing mappings on newer Darwin/arm64.

The dyld shared cache path is marked unsafe in comments because the needed data is spread across memory and the code creates a broad memory-backed image slice. Cursor offsets into `__LINKEDIT` are reconstructed manually, so slide or file-offset mistakes can corrupt symbol reads.

`check_uuid_matches` brute-force scans the entire dSYM slice for a UUID rather than parsing a specific load command. This is permissive and simple but can theoretically accept a file containing the bytes by coincidence.

`add_symbol` initially sets symbol size to the remaining text size and relies on later canonicalisation. Any bug in sorting/clipping can produce oversized, overlapping, or zero-length symbols. Name handling also strips a leading underscore by incrementing the interned string pointer, which is intentional but delicate.

Running `dsymutil` is external-process behavior controlled by options. It can be expensive, fail due to permissions, or produce an unmatched dSYM; the code handles failure by warning or returning success without DWARF for many cases.

## Test and Build Signals

This file builds only for `VGO_darwin` and varies by `VG_WORDSIZE`, `DARWIN_VERS`, and architecture macros such as x86, amd64, arm64, and ppc variants. Build coverage should include both thin and fat Mach-O configurations where possible.

Runtime signals include verbosity messages for RX/RW mappings, symbol table sizes, dSYM paths, stale UUID warnings, `dsymutil` command execution, and DWARF-reading messages. `di->trace_symtab` provides raw and final nlist symbol traces.

Tests should cover thin binaries, fat binaries with a matching architecture slice, static binaries without `LC_DYSYMTAB`, dynamic binaries with external and local symbols, no-UUID binaries, correct dSYM UUID, stale dSYM UUID, missing dSYM with `--dsymutil=no`, optional dsymutil regeneration, systemish-library skip behavior, and dyld shared cache memory mode with valid `__LINKEDIT` reconstruction.
