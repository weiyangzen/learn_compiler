# Research: sources/nasm/output/outieee.c

## Purpose
`outieee.c` implements NASM's `ieee` output format, producing IEEE-695/LADsoft-variant object files when `OF_IEEE` is enabled. It translates NASM sections, labels, raw bytes, reserved space, addresses, relocations, entry points, and optional LADsoft debug records into textual IEEE records.

## Important APIs/Data Structures
The backend is exported through `of_ieee`, with callbacks such as `ieee_init()`, `ieee_out()`, `ieee_deflabel()`, `ieee_segment()`, `ieee_sectalign()`, `ieee_segbase()`, `ieee_directive()`, and `ieee_cleanup()`. Core structures include `ieeeSection` for section state, `ieeeObjData` for chunked section bytes, `ieeeFixupp` for relocation expressions, `ieeePublic` for public/local symbols, `ieeeExternal` plus `ExtBack` for extern index lookup, `FileName` and `Array` for debug metadata, and `ladsoft_debug_form` for the debug callback table.

## Control Flow
Initialization records the input filename and resets global section, symbol, external, and checksum state. Section selection creates or reuses `ieeeSection` entries and handles attributes such as `private`, `public`, `common`, `use16`, `use32`, and absolute starts. Output callbacks append bytes to per-section hunks, reserve zero bytes, and install fixups for absolute, relative, external, segment, and `WRT` references. Cleanup calls `ieee_write_file()`, which emits module/comment/date records, section definitions, entry address, publics, externals, optional types/locals/line records, section data, relocation expressions, checksums, and the module end record before freeing state.

## Dependencies
This file depends on NASM core headers for output callbacks, segment allocation, label feedback, diagnostics, typed output records, official compile time, `nasm_malloc`/`nasm_free`, `strlcpy`, `vsnprintf`, and `OUT_LEGACY` from `outlib.h`. It also relies on `null_debug_form`/`null_debug_directive` for debug-format fallback.

## Integration Points
`of_ieee` registers the format name, extension, text-output flag, supported bits, debug format array, and all assembler backend callbacks. `backend_label()` feedback in `ieee_segment()` lets the label manager assign NASM segment IDs while the backend stores IEEE indices. The LADsoft debug format uses the same backend section machinery, including a synthetic `??LINE` segment.

## Risks
The implementation is old-format-specific and contains LADsoft extensions such as `Y` variables for external segment bases, so linker compatibility is narrow. Fixup classification depends on NASM segment-number conventions and external back-reference arrays. ASCII record formatting uses fixed local buffers and asserts on overflow. The backend zero-fills `OUT_RESERVE`, so sparse or BSS-like behavior is not represented as compact uninitialized data.

## Test/Build Signals
Build coverage requires compiling with `OF_IEEE`. Runtime signals include correct `-f ieee` object generation for raw data, publics, externs, `..start`, `WRT`, relative references, `uppercase`, section alignment, and LADsoft debug line/type records. Useful regressions compare emitted IEEE text records and checksums, and link compatibility should be tested with a consumer that understands the LADsoft variant.
