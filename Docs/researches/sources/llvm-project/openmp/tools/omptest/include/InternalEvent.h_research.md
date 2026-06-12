# Research: sources/llvm-project/openmp/tools/omptest/include/InternalEvent.h

## Purpose
This header declares ompTest's concrete internal event representations for OMPT callbacks and assertion-only events.

## Important APIs/data structures
It defines `expectedDefault(TypeName)` as a sentinel, declares `util::makeHexString`, and provides many `omptest::internal` event structs derived from `EventBase<T>`, including thread, parallel, work, dispatch, task, sync, target, device, buffer, and assertion events. It also declares specialized equality operators and registers event type traits.

## Control flow
Each event struct stores the fields observed from an OMPT callback or expected by an assertion constructor. `EventBase` supplies the runtime `EventTy` and dispatches equality through `operator==`. Events with extra diagnostics override `toString`; others inherit the basic implementation or default equality.

## Dependencies
It includes `InternalEventCommon.h`, `<cstring>`, `<limits>`, and `<omp-tools.h>`. It relies on OMPT record and callback types for target/device tracing fields.

## Integration points
`OmptAssertEvent` owns these objects behind `std::unique_ptr<InternalEvent>`. `InternalEvent.cpp` implements stringification, and `InternalEventOperators.cpp` implements semantic comparisons.

## Risks
The default templated equality operator returns true for event types without a specialized comparator, so unimplemented events only compare by type. Sentinel values use `numeric_limits<T>::min()`, which must not collide with meaningful expected values.

## Test/build signals
Compile coverage comes from building `omptest`. Runtime assertion quality depends on whether the relevant event type has a precise comparator and useful `toString` implementation.
