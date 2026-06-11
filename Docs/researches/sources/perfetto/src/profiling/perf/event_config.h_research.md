# Research: sources/perfetto/src/profiling/perf/event_config.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/perf/event_config.h`
- Purpose: declares `EventConfig`, `PerfCounter`, `TargetFilter`, and `ProcessSharding` as the canonical parsed representation of perf profiling configuration.
- Important symbols/config: `RecordingMode`, `PerfCounter::{BuiltinCounter,Tracepoint,RawEvent}`, accessor surface for perf attrs, follower events, filter, unwind mode, and guardrail values.
- Dependencies/integration: uses generated config protos and `perf_event_attr`; designed to be consumed by event reader/producer setup code.
- Risks/study notes: stores a full copy of raw `DataSourceConfig`; accessor `perf_attr()` returns a non-const pointer via `const_cast`, so callers can mutate the underlying syscall struct even on a const `EventConfig`.
