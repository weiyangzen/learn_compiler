# Research: sources/valgrind/coregrind/m_debuginfo/readpdb.c

## Purpose

`readpdb.c` reads Microsoft PDB debug information for PE images loaded into Valgrind on Unix-like hosts. It recognizes PE section layout, opens old `JG` and newer `DS` PDB container formats from an already mapped PDB image, extracts CodeView symbols, line tables, string tables, and FPO unwind records, then stores the results in the shared `DebugInfo` storage tables.

## Important APIs and Data Structures

- Public entry points are `ML_(read_pdb_debug_info)()` for loading PDB debug data into a `DebugInfo`, and `ML_(find_name_of_pdb_file)()` for discovering a PDB path embedded in a PE file.
- PE structures include `IMAGE_DOS_HEADER`, `IMAGE_NT_HEADERS`, `IMAGE_SECTION_HEADER`, and section flags such as `IMAGE_SCN_CNT_CODE`, `IMAGE_SCN_CNT_INITIALIZED_DATA`, `IMAGE_SCN_CNT_UNINITIALIZED_DATA`, and `IMAGE_SCN_MEM_DISCARDABLE`.
- PDB container structures include `PDB_JG_HEADER`, `PDB_DS_HEADER`, `PDB_JG_TOC`, `PDB_DS_TOC`, `PDB_JG_ROOT`, and `PDB_DS_ROOT`.
- Stream header structures include `PDB_TYPES`, `PDB_TYPES_OLD`, `PDB_SYMBOLS`, `PDB_SYMBOLS_OLD`, `PDB_SYMBOL_FILE`, and `PDB_SYMBOL_FILE_EX`.
- CodeView symbol records are represented by `union codeview_symbol` and many `S_*` record IDs. The implemented symbol cases focus on public symbols and procedures across V1, V2, and V3 formats.
- Line structures include the older segment/file layout parsed by `DEBUG_SnarfLinetab()` and the newer `codeview_linetab2_file` / `codeview_linetab2_block` layout parsed by `codeview_dump_linetab2()`.
- `struct pdb_reader` abstracts `JG` versus `DS` stream access with a `read_file` callback plus format-specific header, TOC, and root pointers.

## Control Flow

`ML_(read_pdb_debug_info)()` first validates the loaded PE image via the DOS and NT signatures, then scans PE section headers to populate `di->fsm.maps`, `di->text_*`, `di->data_*`, and `di->bss_*`. Non-discardable initialized code sections become executable mappings, initialized data sections become writable mappings, and uninitialized data contributes BSS metadata. The first real code section establishes the primary text range, with later code sections extending `text_size`.

After PE mapping setup, `find_pdb_header()` checks the PDB header text, extracts the signature following the control-Z marker, and returns the aligned PDB header. The top-level loader initializes either the `DS` or `JG` reader, reads stream 1 as the root stream, validates root version/timestamp best-effort, and calls `pdb_dump()`.

`pdb_dump()` reads well-known streams 2 and 3 for type and symbol headers, reads the `/names` stream when present, and reads stream 5 as FPO data when text is present. FPO data is sorted, stripped of zero-length and duplicate ranges, truncated to remove overlaps, biased by the PE load address, filtered to the text range, and summarized with min/max addresses.

Symbol extraction happens in two passes: a global symbol stream from `symbols.gsym_file`, then each module stream listed in the symbol header. `DEBUG_SnarfCodeView()` walks length-prefixed CodeView records and converts supported public and procedure records into `DiSym` entries through `ML_(addStr)()` and `ML_(addSym)()`. Many local data, parameter, type, thunk, register, compiler, and block records are intentionally ignored.

Line extraction uses `DEBUG_SnarfLinetab()` for older line tables and `codeview_dump_linetab2()` for newer blocks. Both derive file/dirname indexes with `ML_(addFnDn)()` and emit address ranges through `ML_(addLineInfo)()`. After all streams are processed, `ML_(read_pdb_debug_info)()` canonicalizes all tables with `ML_(canonicaliseTables)()`, notifies redirection via `VG_(redir_notify_new_DebugInfo)()`, and marks `di->have_dinfo`.

`ML_(find_name_of_pdb_file)()` is separate discovery logic. It creates a temporary file, runs `strings '<pe>' | grep -E '\.pdb$|\.PDB$'`, reads the result, validates a single newline-terminated candidate, strips the newline, and returns the allocated path.

## Dependencies

This file depends on Valgrind core headers for basics, debuginfo, file I/O, printing, process execution, options, xarrays, and redirection. It uses debug-info private helpers from `priv_misc.h`, `priv_image.h`, `priv_d3basics.h`, `priv_storage.h`, and its own `priv_readpdb.h`. It depends heavily on storage APIs such as `ML_(addStr)`, `ML_(addFnDn)`, `ML_(addSym)`, `ML_(addLineInfo)`, and `ML_(canonicaliseTables)`. It also relies on `VG_(ssort)`, `VG_(memcpy)`, `VG_(strlen)`, `VG_(system)`, `VG_(mkstemp)`, `VG_(stat)`, and Valgrind diagnostic options.

## Integration Points

The main integration point is the debuginfo loader path that calls `ML_(read_pdb_debug_info)()` with the mapped PE image, mapped PDB image, load address, bias, filename, and PDB mtime. The output integrates into the generic `DebugInfo` model: PE mappings are added to `di->fsm.maps`, symbols go to `di->symtab`, lines go to `di->loctab`, FPO entries go to `di->fpo`, and canonicalization prepares the data for lookup. Redirection is notified after successful canonicalization so newly loaded symbols are visible to Valgrind's redirection machinery.

The file also bridges Windows PDB data to the format-neutral storage layer. It translates segment-relative CodeView addresses through PE section virtual addresses plus the current PE AVMA, uses `ML_(addLineInfo)()` so line ranges are clipped and validated by storage, and relies on `ML_(canonicaliseTables)()` to handle overlapping or duplicate ranges.

## Risks

- PDB parsing has many unchecked assumptions about stream sizes, block lists, segment indexes, string-table offsets, and record lengths. Some code has explicit FIXME comments noting missing bounds checks.
- `pdb_ds_read()` rejects implausibly large streams, but `pdb_jg_read()` has less defensive size handling.
- Public symbol records sometimes use placeholder sizes such as `4000`, so canonicalization is required to reduce overlaps, and symbol extent may still be approximate.
- `DEBUG_SnarfCodeView()` copies names into a fixed 4096-byte buffer. V3 public symbols clamp length, but older Pascal-string paths assume source record sizes are trustworthy.
- Line table parsing trusts segment numbers and table offsets enough to index PE sections and line arrays directly.
- `ML_(find_name_of_pdb_file)()` shells out using the PE filename inside a generated command string. It quotes the filename, but command construction remains a brittle discovery mechanism and depends on external `strings` and `grep -E`.
- The loader always marks success after `pdb_dump()` for recognized signatures, even if many optional streams are absent or unsupported. This matches the best-effort model but can hide partial loads.

## Test and Build Signals

Useful build signals are successful compilation on the guarded host OS paths (`VGO_linux`, `VGO_darwin`, `VGO_solaris`, `VGO_freebsd`) and no struct layout assertion failures such as `sizeof(FPO_DATA) == 16`. Runtime signals include verbosity logs for PDB processing, PE section scans, counts for symbols/lines/line2s/FPOs read, no warnings for wrong PDB timestamp on matching files, and successful canonicalization without overlap assertions. Functional tests should cover `DS` and `JG` PDBs, global and module CodeView records, old and new line table formats, absent `/names` stream fallback, malformed stream sizes, and FPO tables with duplicates, zero-length entries, overlaps, and out-of-text ranges.
