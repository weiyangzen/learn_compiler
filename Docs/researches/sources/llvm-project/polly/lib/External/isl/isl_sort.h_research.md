# Research: sources/llvm-project/polly/lib/External/isl/isl_sort.h

## Purpose
This header declares isl's generic sort helper.

## Important APIs and Data Structures
The single API is `isl_sort`, taking a base pointer, element count, element size, comparator with a user argument, and that user argument. It returns zero on success and negative on allocation failure.

## Control Flow
The header contains no implementation. It establishes the comparator contract consumed by `isl_sort.c`.

## Dependencies
It includes `stddef.h` for `size_t`.

## Integration Points
Any internal module needing a sort with comparator context can include this header. It is used by SCC scheduler code to sort integer node arrays.

## Risks
The API is low-level and untyped. Callers must pass correct element sizes and comparator functions compatible with their array contents.

## Test/Build Signals
Compile and link success against `isl_sort.c` is the main signal. Runtime coverage appears through users that require deterministic sorted arrays.
