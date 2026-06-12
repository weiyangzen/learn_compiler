# Research: sources/valgrind/include/pub_tool_debuginfo.h

## Purpose

`pub_tool_debuginfo.h` exposes Valgrind's public debug-info lookup API to tools. It maps instruction and data addresses to source files, functions, line numbers, object names, stack/global variable blocks, inlined call frames, and mapped-object section metadata.

## Important APIs and Data Structures

Key APIs include `VG_(current_DiEpoch)`, `VG_(get_filename)`, `VG_(get_fnname)`, `VG_(get_linenum)`, `VG_(get_filename_linenum)`, `VG_(get_fnname_if_entry)`, `VG_(get_datasym_and_offset)`, `VG_(get_data_description)`, `VG_(get_objname)`, and `VG_(describe_IP)`. `InlIPCursor` drives inline-call traversal through `VG_(new_IIPC)`, `VG_(next_IIPC)`, and `VG_(delete_IIPC)`. `StackBlock` and `GlobalBlock` describe local and global memory blocks. `DebugInfo` is an opaque mapped-object handle with accessors for text, bss, plt, got, soname, filename, and text bias. `Vg_FnNameKind` classifies normal, `main`, and below-main functions; `VgSectKind` classifies object sections.

## Control Flow

Typical address symbolization obtains a `DiEpoch`, calls one or more lookup functions, and immediately consumes or copies returned strings. Inline-aware reporting creates an `InlIPCursor`, repeatedly calls `VG_(describe_IP)` while `VG_(next_IIPC)` succeeds, then deletes the cursor. Object traversal uses `VG_(next_DebugInfo)`.

## Dependencies

It includes `pub_tool_basics.h` for `DiEpoch`, addresses, and primitive types, and `pub_tool_xarray.h` for returned arrays. It depends conceptually on the debug-info module, demangling, address-space mapping state, and stack/thread state for data descriptions.

## Integration Points

Error reporting, stack traces, leak reports, replacement/wrapper diagnostics, gdbserver output, and tool-specific location commands all use this API to turn raw addresses into user-facing source artifacts. `di_handle` values from memory tracking callbacks connect mapped memory events to global-block queries.

## Risks

Returned strings are core-owned and often not persistent. Function-name strings can be invalidated by later demangler calls, including indirect calls through error management. `DiEpoch` must match the mapping epoch for the address. `next_DebugInfo` order is unstable after queries. Callers must free returned `XArray` objects when documented.

## Test and Build Signals

Signals include stack-trace and error-output tests with symbols, stripped binaries, inlined functions, dlopen/dlclose, global and stack variable descriptions, and `--keep-debuginfo` behavior. Build signals include availability of `XArray`, VEX address types, and debug-info platform readers.
