# Research: sources/llvm-project/openmp/tools/omptest/src/OmptCallbackHandler.cpp

## Purpose
Implements the singleton callback relay used by ompTest. Each OMPT callback handler method constructs an `OmptAssertEvent` and either records it for replay or forwards it to registered listeners.

## Important APIs/Data Structures
The global `OmptCallbackHandler *Handler` backs `OmptCallbackHandler::get()`. Important methods are `subscribe`, `clearSubscribers`, `replay`, `recordEvent`, and many `handle*` methods for thread, task, parallel, target, device, tracing buffer, work, dispatch, and assertion sync events.

## Control Flow
Every `handle*` method follows the same branch: if record-and-replay is enabled, append an event to `RecordedEvents` and return; otherwise iterate `Subscribers` and call `notify` with a generated event. `clearSubscribers` first replays recorded events, then clears the subscriber list.

## Dependencies
Depends on `OmptCallbackHandler.h`, `OmptAssertEvent` factory functions, listener notification APIs, OMPT C types, and the state fields declared in the handler header.

## Integration Points
Called exclusively by `OmptTester.cpp` callback stubs and by tests that synthesize assertion sync points. Subscribers are asserters or reporters from `OmptAsserter.cpp` and standalone test cases.

## Risks
`replay` moves each stored event into every subscriber, so after the first subscriber the event may be moved-from. The global singleton is manually allocated and deleted, with no synchronization around subscriber mutation. The hard-coded event names are user-visible in reporter output.

## Test/Build Signals
Indirectly exercised by OMPT runtime tests and by standalone test execution in `OmptTesterStandalone.cpp`. Unit tests mostly validate the event objects consumed by this handler rather than handler concurrency.
