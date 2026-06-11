# Research: sources/perfetto/include/perfetto/profiling/pprof_builder.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/profiling/pprof_builder.h`
Declares trace-to-pprof conversion APIs. Important symbols are `ProfileType`, `SerializedProfile`, `ConversionMode`, `ConversionFlags`, and `TraceToPprof(...)`, which depends on `trace_processor::TraceProcessor` and can filter by pid/timestamps. Integration role is export/conversion tooling; risk is that the header exposes only coarse mode/flag control, so output shape and symbolization details depend on unseen implementation.
