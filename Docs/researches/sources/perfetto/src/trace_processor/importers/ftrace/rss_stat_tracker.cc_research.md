# Research: sources/perfetto/src/trace_processor/importers/ftrace/rss_stat_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/rss_stat_tracker.cc`
- Purpose: maps Linux RSS/swap accounting tracepoints into process/thread counters, with special handling for `mm_id` ownership.
- Important symbols: `ParseRssStat` overloads decode both `rss_stat` and `rss_stat_throttled`; `GetProcessMemoryKey` maps numeric members to logical series names; `FindUtidForMmId` maintains `mm_id -> utid` and handles `curr` semantics, including stale-thread cleanup.
- Dependencies/integration: uses `ProcessTracker`, `EventTracker::PushProcessCounterForThread`, `StatsTracker`, and pbzero `kmem`/synthetic schemas.
- Risks/study notes: unknown `member` falls through to `"unknown"` in helper, but caller still checks falsiness, so visible implementation will never hit `rss_stat_unknown_keys`; unknown members instead become an `"unknown"` counter series. Mapping correctness depends on observing `curr=true` events before `curr=false` consumers.
