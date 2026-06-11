# Research: sources/perfetto/include/perfetto/ext/base/waitable_event.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/waitable_event.h`
Purpose: simple cross-thread notification primitive backed by condition variable. Important symbols: `WaitableEvent::Wait` and `Notify`, with internal `notifications_` count. Dependencies/integration: lightweight synchronization utility for tests or orchestration code. Risks/study: semantics are counting notifications rather than reset/manual-reset style named events.
