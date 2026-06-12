# Research: sources/newlib-cygwin/newlib/libc/machine/hppa/DEFS.h

## Purpose
Defines HPPA assembly entry/exit, segment, profiling, and naming macros used by machine assembly routines.

## Important APIs/Data Structures
Important APIs are `BANNER`, `ENTRY`, `ENTRYC`, `EXIT`, `EXITC`, `TEXT_SEGMENT`, `RO_SEGMENT`, `DATA_SEGMENT`, and `BSS_SEGMENT`. Under `PROF`, entry/exit macros save arguments and call `_mcount`.

## Control Flow
No runtime flow unless macros are expanded. Expanded entry macros define procedures, call-info, labels, optional profiling setup, and export directives; exit macros return through `rp` and close procedure metadata.

## Dependencies
Depends on `pcc_prefix.s` for register aliases and on HPPA assembler directives such as `.PROC`, `.CALLINFO`, `.ENTRY`, `.EXIT`, and `.EXPORT`.

## Integration Points
Included by HPPA assembly files for consistent symbol definitions, profiling support, and ABI metadata.

## Risks
Risks include macro changes affecting every HPPA assembly function, profiling frame-size correctness, and assembler dialect compatibility between old HP-UX style and GNU-style segments.

## Test/Build Signals
Assemble all HPPA machine assembly with and without `PROF`; verify exported symbols and unwind/call metadata where available.
