# Research: sources/lttng-tools/src/common/poller.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/poller.hpp`
- Purpose: public declaration of the `lttng::poller` abstraction, its event enum/bit operators, timeout types, and `fmt` formatter specialization.
- Important symbols: `poller::event_type`, `timeout_type`, `timeout_ms`, `event_callback`, `add/modify/remove/poll`, and `fmt::formatter<lttng::poller::event_type>`.
- Dependencies: exception/format helpers, `file-descriptor.hpp`, epoll headers, STL containers/chrono/function.
- Integration role: defines the small modern C++ polling API used by code that wants exceptions, RAII fd ownership, and human-readable logging of event sets.
- Risks/study notes: the type is intentionally non-copyable/non-movable; the formatter mirrors the bitmask logic and is useful for diagnostics; `event_type` is a byte-sized bitmask, so ABI and operator behavior are simple and explicit.
