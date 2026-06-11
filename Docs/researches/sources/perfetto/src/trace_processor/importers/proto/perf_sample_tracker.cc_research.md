# Research: sources/perfetto/src/trace_processor/importers/proto/perf_sample_tracker.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/perf_sample_tracker.cc`
- Purpose: creates per-sequence/per-CPU perf counter tracks and perf-session rows based on `PerfSampleDefaults` or legacy assumptions.
- Key symbols: `StringifyCounter`, `InternCounterName`, `GetSamplingStreamInfo`, `CreatePerfSession`, `SamplingStreamInfo`.
- Dependencies/integration: uses `TrackTracker`, `StatsTracker`, `TraceStorage` `perf_session` table, and perf-related proto decoders from trace packet defaults.
- Risks/study notes: absence of defaults implies legacy `cpu-clock`; counter naming merges explicit config names, enum-derived names, tracepoints, raw events, and modifier suffixes; process-sharding metadata is written into stats per perf session.
