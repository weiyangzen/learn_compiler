# Research: sources/newlib-cygwin/newlib/libc/search/bsd_qsort_r.c

## Purpose
Builds the BSD-signature `qsort_r` implementation by defining `I_AM_QSORT_R` and including the shared `qsort.c` body.

## Important APIs/Data Structures
`__bsd_qsort_r(void *, size_t, size_t, void *, cmp_t *)` generated from `qsort.c`.

## Control Flow
There is no standalone runtime flow in this file; preprocessing selects the BSD comparator calling convention before compiling the shared Bentley-McIlroy sort implementation.

## Dependencies
`qsort.c`, `_ansi.h`, `sys/cdefs.h`, `stdlib.h`, and EL/IX level 4 make gating.

## Integration Points
Provides the BSD reentrant sort entry point without duplicating the algorithm source.

## Risks
Any change to `qsort.c` affects all three variants. Comparator argument order differs from GNU `qsort_r`, so symbol naming and prototypes must stay distinct.

## Test/Build Signals
Compiled only at the make fragment's EL/IX level 4 path. Tests should verify thunk delivery order and sorted output independently from GNU `qsort_r`.
