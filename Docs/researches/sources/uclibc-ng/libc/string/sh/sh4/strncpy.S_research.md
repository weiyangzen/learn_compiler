# Research: sources/uclibc-ng/libc/string/sh/sh4/strncpy.S

## Purpose
SH4 bounded `strncpy` implementation with zero padding after source terminator.

## Important APIs/Data Structures
Exports `strncpy; uses r4 destination`, `r5 source`, `r6 count`, `index in r0`, `and destination cursor in r2`.

## Control Flow
It copies source bytes while count remains and source is nonzero. If a NUL is reached before `n`, it continues storing zero bytes until the bound is satisfied, then returns destination.

## Dependencies
Depends on `<sysdep.h>`, SH4 assembler syntax, and endian/FPU feature macros where included.

## Integration Points
Provides the SH4-specific libc `strncpy` implementation in the architecture string directory.

## Risks
Risks include SH delay-slot behavior, alignment dispatch, endian-specific byte shuffling in memcpy, optional FPU state handling, and exact `strncpy` padding semantics.

## Test/Build Signals
Assemble under SH4 configurations with and without FPU/little-endian options as applicable. Runtime tests should cover all alignments, short sizes, long cache-line loops, and terminator positions for string routines.
