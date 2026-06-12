# Research: sources/llvm-project/openmp/tools/omptest/include/InternalEventCommon.h

## Purpose
This header defines the common base machinery for ompTest internal events.

## Important APIs/data structures
`EventTy` enumerates implementation-only and OMPT-observable event types. `InternalEvent` stores the event type and exposes virtual `equals` and `toString`. `EventTypeOf<T>` and `event_type_trait` map concrete event classes to enum values. `EventBase<Derived>` is the CRTP base for typed events.

## Control flow
Concrete events derive from `EventBase<Concrete>`. The base constructor initializes `InternalEvent::Type` from the trait. `equals` uses `dynamic_cast` to confirm the observed type and then dispatches to `operator==` for the derived type.

## Dependencies
It includes `omp-tools.h`, `<cassert>`, and `<string>`. The concrete traits are declared elsewhere after event class definitions.

## Integration points
`InternalEvent.h` uses this base layer for every event struct. `OmptAssertEvent` and asserters compare events through `InternalEvent::equals`.

## Risks
If a new event struct lacks an `event_type_trait`, it will not compile. If it lacks a specialized `operator==`, default equality may be too permissive once `InternalEvent.h`'s fallback is visible.

## Test/build signals
The main build signal is successful compilation of every event type trait. Runtime signal is correct type-based dispatch during assertion comparisons.
