# Research: sources/uclibc-ng/libc/string/sh/sh4/strcpy.S

## Purpose
SH4 simple `strcpy` byte-loop implementation.

## Important APIs/Data Structures
Exports `strcpy; uses r4 destination`, `r5 source`, `r2 cursor`, `and returns original destination in r0`.

## Control Flow
Copies one byte from source to destination, advances until the copied byte is zero, then returns the original destination.

## Dependencies
Depends on `<sysdep.h>`, SH4 assembler syntax, and endian/FPU feature macros where included.

## Integration Points
Provides the SH4-specific libc `strcpy` implementation in the architecture string directory.

## Risks
Risks include SH delay-slot behavior, alignment dispatch, endian-specific byte shuffling in memcpy, optional FPU state handling, and exact `strncpy` padding semantics.

## Test/Build Signals
Assemble under SH4 configurations with and without FPU/little-endian options as applicable. Runtime tests should cover all alignments, short sizes, long cache-line loops, and terminator positions for string routines.
