# Research: sources/newlib-cygwin/newlib/libc/search/qsort_r.c

## Purpose
Builds the GNU-signature `qsort_r` implementation by defining `_GNU_SOURCE` and `I_AM_GNU_QSORT_R` before including `qsort.c`.

## Important APIs/Data Structures
`qsort_r(void *, size_t, size_t, cmp_t *, void *)` generated from `qsort.c`.

## Control Flow
This file only selects preprocessor mode; the included shared sort body calls the comparator with GNU argument order and passes the thunk as the final argument.

## Dependencies
`qsort.c`, GNU prototype exposure, and EL/IX level 4 make gating.

## Integration Points
Exports the GNU-compatible `qsort_r` API while sharing the same core implementation as `qsort` and BSD `qsort_r`.

## Risks
The GNU and BSD variants have incompatible comparator signatures. Header declarations and users must match the compiled symbol variant to avoid ABI-level miscalls.

## Test/Build Signals
Compiled only above EL/IX level 3. Tests should confirm comparator thunk usage, ordering, and that the public prototype matches GNU order.
