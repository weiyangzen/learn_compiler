# Research: sources/perfetto/src/trace_processor/importers/perf/perf_event_attr.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_event_attr.cc`
Purpose: wraps raw `perf_event_attr` with derived metadata used by tokenization and counter-track creation. Important symbols: offset calculators (`TimeOffsetFrom*`, `IdOffsetFrom*`, `GetSampleIdSize`), `ExtractClockId`, constructor precomputations, `GetOrCreateCounter`, and counter-track builders for global/CPU tracks. Dependencies/integration: used by `PerfInvocation`, `Record`, and downstream counter parsing; depends on clock tracking, track/args trackers, and counter/track tables. Risks/study notes: the offset logic assumes sampled fields are 8 bytes wide, unknown Linux `clockid` values map to `BUILTIN_CLOCK_UNKNOWN`, and `is_timebase()` is a heuristic based on `sample_period` rather than a directly encoded semantic.
