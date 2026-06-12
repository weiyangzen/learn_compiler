# Research: sources/valgrind/include/pub_tool_sparsewa.h

## Purpose

`pub_tool_sparsewa.h` declares `SparseWA`, a sparse word-to-word mapping with a cut-down WordFM-like interface for tools.

## Important APIs and Data Structures

`SparseWA` is opaque. APIs include `VG_(newSWA)`, `VG_(deleteSWA)`, `VG_(addToSWA)`, `VG_(delFromSWA)`, `VG_(lookupSWA)`, `VG_(initIterSWA)`, `VG_(nextIterSWA)`, and `VG_(sizeSWA)`. Keys and values are `UWord`.

## Control Flow

Callers create a sparse map with allocator callbacks, add or overwrite bindings, delete bindings while optionally retrieving old values, look up keys, and iterate after calling `initIterSWA`. Modifying the map after initializing iteration makes subsequent iterator behavior undefined.

## Dependencies

It includes `pub_tool_basics.h` for `UWord`, `SizeT`, `HChar`, and `Bool`. It depends conceptually on the core sparse word-array implementation.

## Integration Points

SparseWA is suitable for sparse address-indexed or word-indexed metadata where a full dense array would be too large. It can replace heavier map structures when only word keys and word values are needed.

## Risks

`sizeSWA` is O(N), not O(1). Iterating after modification is explicitly unsafe and likely to crash. The interface stores only word-sized values, so callers must manage pointer/integer interpretation carefully.

## Test and Build Signals

Signals include add-overwrite return values, delete old-value behavior, missing lookup behavior, iteration over all bindings, modification-during-iteration negative tests, and size cost/accuracy checks.
