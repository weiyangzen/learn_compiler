# Research: sources/llvm-project/openmp/tools/omptest/src/OmptAsserter.cpp

## Purpose
Implements ompTest listener, asserter, event reporter, and target-event group behavior. It turns expected `OmptAssertEvent` sequences or sets into pass/fail state as OMPT callback events arrive.

## Important APIs/Data Structures
Key classes are `OmptListener`, `OmptAsserter`, `OmptSequencedAsserter`, `OmptEventAsserter`, `OmptEventReporter`, and `OmptEventGroupInterface`. Shared static weak pointers make all asserters reuse one logger and one event-group coordinator. `AssertState`, `AssertMode`, `ObserveState`, and `EventTy` drive assertion semantics.

## Control Flow
`notify` filters inactive and suppressed events before dispatching to `notifyImpl`. The sequenced asserter checks sync points, excess events, suspension markers, and the next regular event in order. The set asserter searches all remaining expected events and erases matches. `checkState` fails remaining required events.

## Dependencies
Depends on `OmptAsserter.h`, `Logging.h`, internal event classes, OMPT event payload types, `<algorithm>`, and mutex/shared pointer facilities exposed by the header.

## Integration Points
Receives notifications from `OmptCallbackHandler`; used by standalone test cases and library assertions. `verifyEventGroups` integrates target begin/end, target data op, submit, and buffer records so async device records can be associated with target regions.

## Risks
`deprecateActiveEventGroup` dereferences `EventGroup` when it is `end()` if no active group exists and no deprecated group exists. `verifyEventGroups` assumes observed event pointers match their `EventTy`; bad construction can reach critical logging and `__builtin_unreachable`. Strict/relaxed mode behavior is order-sensitive.

## Test/Build Signals
`asserter-seq-test.cpp` directly validates default state, suppression, sync points, excess notification, suspension, and target group behavior. Build coverage comes through `omptest-unittests`.
