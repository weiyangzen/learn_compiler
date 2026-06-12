# Research: sources/llvm-project/orc-rt/include/orc-rt/IntervalSet.h

## Purpose
Builds a sorted interval set on top of `IntervalMap`.

## Important APIs/Data Structures
Defines `IntervalSet<KeyT, Coalescing>`, `value_type`, and a custom `const_iterator` that exposes interval pairs. Internally stores `IntervalMap<KeyT, std::monostate, Coalescing>`.

## Control Flow
Insert and erase forward to the underlying map with `std::monostate` values. Iterators wrap map iterators and expose only the interval key pair.

## Dependencies
Depends on `IntervalMap.h` and `<variant>`.

## Integration Points
Useful wherever ORC-RT needs set-like interval tracking while sharing map coalescing logic.

## Risks
Iterator typedefs refer to `ImplMap::iterator` even in const iterator context, which may be fragile depending on map typedef exposure. The same erase preconditions and coalescing behavior as `IntervalMap` apply.

## Test/Build Signals
Compile tests should instantiate const iteration. Runtime tests should check adjacent coalescing, find, and erase results.
