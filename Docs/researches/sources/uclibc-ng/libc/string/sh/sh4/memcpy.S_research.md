# Research: sources/uclibc-ng/libc/string/sh/sh4/memcpy.S

## Purpose
SH4 heavily optimized `memcpy` using alignment cases, large loops, and optional FPU-assisted copy paths on little-endian SH with FPU.

## Important APIs/Data Structures
Exports `memcpy`; includes `<sysdep.h>` and `<endian.h>`; defines `MEMCPY_USES_FPU` conditionally and helper snippets for FPSCR setup/restore and cache-line stores.

## Control Flow
The entry classifies source/destination alignment and size, dispatches to case labels for offsets 0-3, uses large cache-line loops for big copies, and drains word/byte tails.

## Dependencies
Depends on `<sysdep.h>`, SH4 assembler syntax, and endian/FPU feature macros where included.

## Integration Points
Provides the SH4-specific libc `memcpy` implementation in the architecture string directory.

## Risks
Risks include SH delay-slot behavior, alignment dispatch, endian-specific byte shuffling in memcpy, optional FPU state handling, and exact `strncpy` padding semantics.

## Test/Build Signals
Assemble under SH4 configurations with and without FPU/little-endian options as applicable. Runtime tests should cover all alignments, short sizes, long cache-line loops, and terminator positions for string routines.
