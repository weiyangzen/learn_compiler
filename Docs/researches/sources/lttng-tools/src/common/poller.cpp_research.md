# Research: sources/lttng-tools/src/common/poller.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/poller.cpp`
- Purpose: C++ epoll wrapper that maps internal `event_type` flags to Linux epoll events and dispatches registered callbacks.
- Important symbols: `to_epoll_events()`, `from_epoll_events()`, `lttng::poller::{poller, add, modify, remove, poll, _epoll}`.
- Dependencies: `common/poller.hpp`, exception/error helpers, Linux `epoll_*` APIs.
- Integration role: newer event-driven code can depend on this instead of open-coded epoll bookkeeping.
- Risks/study notes: callbacks are stored by raw fd integer and dispatched after `epoll_wait`; `poll(timeout_ms)` rejects non-positive durations; callback code can call `remove()`/`modify()`, and because `_epoll()` iterates `_event_set` by reference with no extra stabilization, mutation during callback execution is the main behavior to review carefully.
