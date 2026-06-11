# Research: sources/perfetto/src/trace_processor/util/profile_builder.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/profile_builder.h`
Purpose: declares `GProfileBuilder` and its internal dedup/aggregation data structures for pprof generation. Important symbols are `ValueType`, `StringTable`, `AnnotatedFrameId`, `Line`, `Location`, `MappingKey`, `DebugInfo`, `Mapping`, `Function`, `SampleAggregator`, and the staging caches/maps used before final proto emission. Integration role: captures the export model and the object’s one-way lifecycle (`AddSample` until `Build`/finalize). Study note: the header comments clearly document the semantic consequence of frame annotations becoming distinct pprof functions.
