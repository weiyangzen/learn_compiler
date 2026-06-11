# Research: sources/perfetto/protos/perfetto/common/perf_events.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/perf_events.proto`
- Purpose: schema for configuring Linux perf event sampling/counting.
- Important symbols: `PerfEvents.Timebase` with interval oneof (`frequency`/`period`/`poll_period_ms`) and event oneof (`counter`/`tracepoint`/`raw_event`); `Counter`, `Tracepoint`, `RawEvent`, `PerfClock`, `EventModifier`; top-level `FollowerEvent`.
- Integration role: data-source config surface for perf-based profiling and hardware/software counter collection.
- Risks: raw events are hardware-specific; polling mode is incompatible with some richer sampling features; sampling rates may be kernel-throttled despite requested values.
- Study notes: comments are unusually operational and clarify how this maps to `perf record` vs `perf stat -I`.
