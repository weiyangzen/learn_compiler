# Research: sources/llvm-project/orc-rt/include/orc-rt/IntervalMap.h

## Purpose
Implements a sorted interval map with optional adjacent-range coalescing.

## Important APIs/Data Structures
Defines `IntervalCoalescing`, `IntervalMapBase<KeyT, ValT>`, and `IntervalMap<KeyT, ValT, Enabled/Disabled>`. Internally uses `std::map<std::pair<KeyT, KeyT>, ValT>` with transparent comparison.

## Control Flow
`find` uses range early-outs and `upper_bound` to locate the interval containing a key. `erase` removes a subrange contained in one existing interval and may split left/right. Coalescing insert merges adjacent intervals with equal values.

## Dependencies
Depends on `<cassert>` and `<map>`.

## Integration Points
Used by memory/address tracking structures that need interval lookup without pulling in LLVM ADT.

## Risks
`erase` assumes the erased range is wholly contained and asserts otherwise. It calls `std::prev(J)` without guarding `J == begin()` after `upper_bound(KS)`, so invalid input before the first range is dangerous. Enabled coalescing requires equality-comparable values.

## Test/Build Signals
Unit tests should cover find boundaries, erase splitting, non-overlap handling, and coalescing versus non-coalescing insertion.
