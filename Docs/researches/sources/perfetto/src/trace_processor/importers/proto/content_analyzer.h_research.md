# Research: sources/perfetto/src/trace_processor/importers/proto/content_analyzer.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/content_analyzer.h`
Defines `ProtoContentAnalyzer`, a `PacketAnalyzer` that groups size samples by field path and packet annotations. Important symbols are `Sample`, `PathToSamplesMap`, `SampleAnnotationHasher`, and `AnnotatedSamplesMap`, which determine the in-memory aggregation model. Integration role is offline profiling/introspection of proto content, not core event extraction. Study note: annotation hashing depends on iteration order of `SampleAnnotation`, so stability relies on that container’s deterministic ordering.
