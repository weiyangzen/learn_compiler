# Research: sources/llvm-project/openmp/tools/omptest/src/InternalEventOperators.cpp

## Purpose
This source implements semantic equality for internal event types whose comparisons need more than default type equality.

## Important APIs/data structures
It defines `operator==` overloads for `ParallelBegin`, `Work`, `Dispatch`, `ImplicitTask`, `SyncRegion`, target and EMI target/data/submit events, device initialize/finalize/load, buffer request/complete, and `BufferRecord`.

## Control flow
Most operators compare required fields and treat `numeric_limits<T>::min()` sentinel values as wildcards. `BufferRecord` first validates record type and target id, then switches by OMPT record type to compare target, target data op, or target submit subrecords, including duration bounds when expected timing fields are set.

## Dependencies
It includes `InternalEvent.h` and uses OMPT enum and record types plus `std::numeric_limits` and `strcmp` through included headers.

## Integration points
`EventBase<Derived>::equals` dispatches to these overloads during `OmptAssertEvent` equality. Asserters depend on these functions for pass/fail decisions.

## Risks
Fields not compared by a given overload are intentionally ignored, which can make assertions less strict than test authors expect. The default equality for other event types remains permissive. Buffer duration comparison assumes non-wrapping device timestamps.

## Test/build signals
Runtime assertion behavior is the main signal: expected events with wildcard sentinel fields should match broader observed events, while concrete fields should reject mismatches.
