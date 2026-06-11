# Research: sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_parser.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_parser.cc`
- Purpose: top-level `ChunkedTraceReader` for ART HPROF files. It initializes the byte iterator/builder, parses incrementally, builds the heap graph at end-of-stream, and populates heap-graph tables.
- Important symbols/config: nested `TraceBlobViewIterator` implements `ByteIterator` over `TraceBlobViewReader`; `PopulateClasses`, `PopulateObjects`, `PopulateReferences`, and `PopulateFieldValues` map graph entities into profiler tables; array blobs are hashed with Murmur and copied into `storage->mutable_hprof_array_blobs()`.
- Dependencies/integration: uses `process_tracker`, `stats_tracker`, heap graph tables, and `TraceStorage`; root graph sample is attached to `upid` for process 0.
- Risks/study notes: `Parse` increments `hprof_header_errors` if header parsing initially fails but still keeps going; `unknown_class_id` in `PopulateObjects` is default-constructed and only used for primitive arrays without a resolved class, which is worth checking against table semantics; parser clears internal maps after each completed graph, so one reader instance is effectively single-graph-at-a-time.
