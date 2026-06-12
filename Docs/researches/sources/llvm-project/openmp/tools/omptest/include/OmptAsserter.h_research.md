# Research: sources/llvm-project/openmp/tools/omptest/include/OmptAsserter.h

## Purpose
This header declares the assertion engines and listener interfaces used to validate OMPT event streams in ompTest.

## Important APIs/data structures
Core types are `AssertMode`, `AssertState`, `OmptListener`, `OmptAsserter`, `OmptSequencedAsserter`, `OmptEventAsserter`, `OmptEventReporter`, and `OmptEventGroupInterface`. Asserters track expected events, notification counts, success counts, active state, suppressed event types, logging, and event group state.

## Control flow
`OmptCallbackHandler` notifies listeners with observed `OmptAssertEvent` objects. `OmptAsserter::notify` filters active/suppressed events and delegates to subclass-specific `notifyImpl`. The sequenced asserter consumes events in order with sync-point and suspend support. The set asserter matches unordered events. The event-group interface tracks active and deprecated groups.

## Dependencies
It includes `Logging.h`, `OmptAssertEvent.h`, and standard containers, mutexes, streams, and assertions.

## Integration points
GoogleTest and standalone fixtures own sequence, set, and reporter instances and subscribe them to `OmptCallbackHandler`. Assertion macros insert expected events into these asserters.

## Risks
Threaded callback notification requires careful mutex use because OMPT callbacks can arrive concurrently. Many host event types are suppressed by default, so tests must permit events they want to observe.

## Test/build signals
Runtime test pass/fail is primarily determined by `checkState()` on sequence and set asserters during fixture teardown.
