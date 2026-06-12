# Research: sources/nasm/output/nullout.c

## Purpose
Provides default no-op output backend helper callbacks for directives, section alignment, reset, and segment-base resolution.

## Important APIs/Data Structures
Exports `null_directive`, `null_sectalign`, `null_reset`, and `null_segbase`. `null_directive` returns `DIRR_UNKNOWN`; `null_segbase` returns the input segment.

## Control Flow
Functions ignore unsupported parameters and either do nothing or return neutral values.

## Dependencies
Depends on `nasm.h`, `nasmlib.h`, and `outlib.h` for directive and backend callback types.

## Integration Points
Used in `ofmt` definitions for formats that do not need custom directives, reset logic, section alignment handling, or segment base translation.

## Risks
Using neutral callbacks for a format that actually needs special handling would produce missing diagnostics or wrong segment behavior.

## Test/Build Signals
Backend compile tests should verify callback signatures. Output format tests should ensure formats with real requirements override these defaults.
