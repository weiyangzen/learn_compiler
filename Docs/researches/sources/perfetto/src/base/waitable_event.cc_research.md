# Research: sources/perfetto/src/base/waitable_event.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/waitable_event.cc`
- Purpose: simple condition-variable based wait/notify primitive counting notifications.
- Important symbols/config: `Wait(uint64_t notifications)` blocks until `notifications_ >= notifications`; `Notify()` increments the counter and wakes all waiters.
- Dependencies/integration: implementation of `perfetto/ext/base/waitable_event.h`.
- Risks/study notes: notification count is monotonic and not reset, so callers wait on ordinal notification numbers rather than one-shot events. Thread-safety annotations are manually suppressed around `std::unique_lock` usage.
