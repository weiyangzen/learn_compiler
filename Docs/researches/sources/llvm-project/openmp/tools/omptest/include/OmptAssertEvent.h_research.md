# Research: sources/llvm-project/openmp/tools/omptest/include/OmptAssertEvent.h

## Purpose
This header declares the public assertion event wrapper used by ompTest macros, callback handlers, and asserters.

## Important APIs/data structures
`ObserveState` distinguishes generated, required, and excluded events. `OmptAssertEvent` exposes static constructors for assertion sync/suspend events, host callbacks, target callbacks, EMI variants, device events, buffer callbacks, and buffer records. It owns an `internal::InternalEvent` through `std::unique_ptr`. `AssertEventGroup` stores target-region grouping state.

## Control flow
Static constructors normalize the name and group, create the matching internal event, and wrap it with an expected observe state. Accessors expose event name, group, expected state, type, internal pointer, and string rendering. Equality compares internal event type and then delegates to the internal event's comparator.

## Dependencies
It includes `InternalEvent.h`, `omp-tools.h`, `<cassert>`, `<limits>`, `<memory>`, and `<string>`. Buffer-record constructors rely on OMPT record layouts.

## Integration points
Assertion macros call these constructors. `OmptCallbackHandler` generates observed events through them. `OmptAsserter` stores and compares them.

## Risks
The type is move-only because it owns a `unique_ptr`; containers and APIs must use moves. Some constructors allocate synthetic OMPT records with `malloc`, so ownership and cleanup semantics depend on the internal event lifetime model. Default sentinels can hide comparisons when overused.

## Test/build signals
Compile success validates constructor declarations against `omp-tools.h`. Runtime signals are assertion matching, mismatch logs, and string output through `toString`.
