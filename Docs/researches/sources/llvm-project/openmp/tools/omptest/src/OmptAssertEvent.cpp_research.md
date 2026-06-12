# Research: sources/llvm-project/openmp/tools/omptest/src/OmptAssertEvent.cpp

## Purpose
This source implements `OmptAssertEvent` construction, accessors, stringification, observe-state naming, and equality.

## Important APIs/data structures
It implements `to_string(ObserveState)`, the private wrapper constructor, static constructors for all declared assertion events, `getEventName`, `getEventGroup`, `getEventExpectedState`, `getEventType`, `getEvent`, `toString`, and `operator==`.

## Control flow
Each static constructor computes an event name and group, allocates the matching `internal::*` event, and returns a move-only wrapper. Buffer-record overloads synthesize `ompt_record_ompt_t` structures with default sentinel fields or specific target/data/submit subrecords. Equality checks both internal event type and internal comparator result.

## Dependencies
It includes `OmptAssertEvent.h` and `<omp-tools.h>`, using OMPT callback, record, target, and device types. It uses `malloc` and `memset` for synthetic record storage.

## Integration points
Assertion macros and callback handlers use these constructors to create expected and observed events. Asserters compare wrappers through the equality operator and log them via `toString`.

## Risks
`to_string(ObserveState)` has no explicit fallback return after the switch. Synthetic records allocated with `malloc` rely on downstream ownership behavior; leaks are possible if not freed elsewhere. Sentinel defaults make assertions concise but can unintentionally weaken checks.

## Test/build signals
Build success confirms constructor signatures match the header. Runtime signals include correct event matching, generated event names, default group assignment, and meaningful mismatch strings.
