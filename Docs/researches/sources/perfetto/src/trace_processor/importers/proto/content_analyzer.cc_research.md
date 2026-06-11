# Research: sources/perfetto/src/trace_processor/importers/proto/content_analyzer.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/content_analyzer.cc`
Aggregates per-proto-field size samples from trace packets and writes summarized rows into experimental proto-content/path tables when extraction finishes. `ProcessPacket` runs `util::SizeProfileComputer` over a `TraceBlobView`, bucketing by `SampleAnnotation`; `OnEventsFullyExtracted` materializes hierarchical path rows, reuses previously inserted prefixes per annotation bucket, and stores counts/byte totals. Dependencies are descriptor pool access, `ArgsTracker`, experimental tables, and `FlatHashMap` hashing over profiler field paths. Risks: aggregation is deferred in memory until EOF, and `total_size`/`size` are written identically here, so consumers must understand this file’s summarization semantics.
