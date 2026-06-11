# Research: sources/lttng-tools/tests/unit/test_poller.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_poller.cpp`
- Purpose: unit-tests the newer C++ `lttng::poller` abstraction using `eventfd` and `timerfd`.
- Important symbols: `poller.add/modify/remove/poll`, `eventfd.increment()/decrement()`, `timerfd.settime()/reset()`, callback-based event reporting.
- Dependencies: C++ wrappers in `common/eventfd.hpp`, `common/poller.hpp`, `common/timerfd.hpp`, `fmt`.
- Integration role: validates readiness notification, callback dispatch isolation across multiple FDs, event-mask changes, removal, and timeout behavior.
- Risks/study notes: timer tests depend on wall-clock elapsed time (`>= 500 ms`) and assert level-triggered behavior if a timerfd is not reset. That makes semantics explicit but timing-sensitive.
