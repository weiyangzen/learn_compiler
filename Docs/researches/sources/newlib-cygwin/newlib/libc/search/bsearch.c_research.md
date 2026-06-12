# Research: sources/newlib-cygwin/newlib/libc/search/bsearch.c

## Purpose
Implements the ANSI C `bsearch` binary search routine.

## Important APIs/Data Structures
`bsearch`, caller-provided comparison callback, element count, element size, lower/upper search bounds.

## Control Flow
Returns null immediately for zero elements or zero element size, then repeatedly probes the midpoint, compares the key with the current element, narrows the lower or upper bound, and returns the matched element pointer or null.

## Dependencies
`stdlib.h`; no system calls or newlib-private state.

## Integration Points
Provides the standard `<stdlib.h>` binary search API and is always included by the search make fragment.

## Risks
The midpoint calculation uses `(lower + upper) / 2`, which is conventional but can overflow for theoretical huge arrays. Correctness depends entirely on caller-sorted data and a consistent comparator.

## Test/Build Signals
Build signal is ordinary libc compilation. Tests should include empty arrays, size zero, missing keys, duplicate keys, and boundary elements.
