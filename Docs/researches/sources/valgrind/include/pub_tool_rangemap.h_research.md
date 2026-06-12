# Research: sources/valgrind/include/pub_tool_rangemap.h

## Purpose

`pub_tool_rangemap.h` declares a range map from `UWord` key ranges to `UWord` values where ranges exactly cover the entire word key space.

## Important APIs and Data Structures

`RangeMap` is opaque. `VG_(newRangeMap)` creates a map initialized with one all-space range bound to an initial value. `VG_(deleteRangeMap)` frees it. `VG_(bindRangeMap)` binds an inclusive `[key_min, key_max]` range to a value and merges adjacent same-valued ranges. `VG_(lookupRangeMap)` returns the containing range and associated value for any key. `VG_(sizeRangeMap)` reports range count, and `VG_(indexRangeMap)` retrieves the indexed component.

## Control Flow

Callers create a map, bind ranges as state changes, and query keys. Binding overwrites existing bindings in the target range and may split or merge internal ranges. Lookup cannot fail because the map always covers the full key space.

## Dependencies

The header uses types from `pub_tool_basics.h`, although it does not include it directly in this file. Consumers must include a basics header before use or rely on an include chain that provides `Alloc_Fn_t`, `Free_Fn_t`, `HChar`, `UWord`, `UInt`, and `Word`.

## Integration Points

Range maps are useful for address-space metadata, shadow-state summaries, permission maps, and any tool state where every address has a default classification that can be overwritten by subranges.

## Risks

`bindRangeMap` is O(N) in the number of ranges, so frequent small updates can be expensive. It asserts if `key_min > key_max`. Because values are only `UWord`, callers needing richer state must store indexes or pointers carefully. Missing direct inclusion of basics can create fragile include-order dependencies.

## Test and Build Signals

Signals include full-space initialization, boundary lookups at zero and max word, range splitting and merging cases, overwrite behavior, index traversal, and compile checks for include-order correctness.
