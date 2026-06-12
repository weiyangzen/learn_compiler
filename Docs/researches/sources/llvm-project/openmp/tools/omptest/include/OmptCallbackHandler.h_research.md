# Research: sources/llvm-project/openmp/tools/omptest/include/OmptCallbackHandler.h

## Purpose
This header declares the singleton dispatcher that converts OMPT callback invocations into `OmptAssertEvent` notifications for ompTest listeners.

## Important APIs/data structures
`OmptCallbackHandler` exposes `get`, `subscribe`, `clearSubscribers`, `replay`, `handleAssertionSyncPoint`, and handler methods for thread, task, implicit task, parallel, device, target, buffer, work, dispatch, and sync-region callbacks. It stores subscriber pointers, a record-and-replay toggle, and recorded events.

## Control flow
OMPT callback implementations call a `handle*` method. The handler creates an assertion event, records it if record/replay is enabled, and otherwise notifies subscribers. `replay` emits stored events later, letting tests assert on early callbacks such as device initialization.

## Dependencies
It includes `OmptAssertEvent.h`, `OmptAsserter.h`, `omp-tools.h`, and `<vector>`. It declares an external global `Handler` pointer.

## Integration points
Test fixtures subscribe asserters and reporters to this handler. OMPT tool callback implementations in the omptest library call these handlers from C callbacks.

## Risks
Subscribers are raw pointers, so fixture setup/teardown must clear them before objects are destroyed. Record/replay of move-only events requires careful implementation to preserve event ownership.

## Test/build signals
Runtime signal is that expected events reach the sequence/set asserters and reporter. Missing handler registration shows up as remaining expected events or absent reports.
