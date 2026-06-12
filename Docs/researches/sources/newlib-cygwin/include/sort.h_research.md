# Research: sources/newlib-cygwin/include/sort.h

## Purpose
Declares a pointer-sorting helper used by GNU support code where a stable local sorting interface is preferred over open-coded sorting.

## Important APIs/Data Structures
The sole API is `sort_pointers(size_t n, void **base, void **scratch)`, which sorts an array of pointers with caller-supplied scratch storage.

## Control Flow
Callers pass the number of entries, the pointer array, and temporary storage. The implementation performs the actual ordering; this header only exposes the prototype.

## Dependencies
Requires `size_t`, so consumers must include or have included a size definition through standard headers. It has C++ linkage guards.

## Integration Points
Used by code that needs deterministic pointer ordering or set-like normalization without embedding a sorting algorithm at each call site.

## Risks
The comparison criterion is implicit in the implementation, likely raw pointer value ordering. Sorting raw pointers can be nonportable if interpreted beyond deterministic internal ordering. `scratch` must be correctly sized by callers.

## Test/Build Signals
Build validation requires the implementation symbol. Functional tests should cover empty, single-element, duplicate, already-sorted, reverse-sorted, and scratch aliasing assumptions.
