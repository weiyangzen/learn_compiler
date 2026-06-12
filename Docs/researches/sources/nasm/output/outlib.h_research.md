# Research: sources/nasm/output/outlib.h

## Purpose
`outlib.h` declares common output-backend helpers, null output/debug callback implementations, a legacy output unpacking macro, and generic section/symbol data structures used by backends that share section and symbol bookkeeping.

## Important APIs/Data Structures
The header exposes `realsize()`, null directive/alignment/reset/debug functions, `OUT_LEGACY`, `ol_init()`, `ol_cleanup()`, `ol_mkloc()`, section lookup/creation wrappers, subsection creation, symbol creation/lookup wrappers, and global list/count accessors. Important structures are `ol_sect`, `ol_sym`, `ol_symlist`, `ol_symhead`, `ol_seg`, `ol_loc`, and enum `ol_seg_type`; flags include `OF_SYMBOL`, `OF_GLOBAL`, `OF_IMPSEC`, and `OF_COMMON`.

## Control Flow
The header's inline wrappers cast generic implementation results into backend-specific `O_Section` and `O_Symbol` types. A backend can define `O_Section`, `O_Symbol`, or `O_Reloc` before inclusion; otherwise the generic types are used. Segment helpers distinguish no segment, absolute segment, section offset, and section-base references.

## Dependencies
It depends on NASM compiler/core definitions, diagnostics, hash tables, SAA buffers, and red-black tree declarations. It also assumes NASM output constants and segment-number conventions from `nasm.h`.

## Integration Points
Legacy backends use `OUT_LEGACY` to unpack `struct out_data` into the older `segto`, `data`, `type`, `size`, `segment`, and `wrt` locals. Newer/shared backends use the `ol_*` section and symbol APIs for object formats that need fast lookup plus deterministic output order.

## Risks
The backend-specific type override mechanism relies on layout compatibility: backend structures must begin with the common fields. Inline casts hide that constraint from the compiler. The null callbacks are intentionally no-ops, so selecting them accidentally can suppress expected directive or debug behavior.

## Test/Build Signals
Signals include successful compilation of legacy and shared backends, correct macro expansion for `OUT_LEGACY`, clean use of null debug arrays, and runtime tests that create sections, symbols, extern-like metasections, common symbols, and subsection indices through the typed wrappers.
