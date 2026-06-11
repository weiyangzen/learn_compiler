# Research: sources/perfetto/src/trace_processor/importers/primes/primes_trace_parser.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/primes/primes_trace_parser.cc`
- Purpose: parses Primes `TraceEdge` messages into slices and flows representing executor activity and causal relationships.
- Key symbols: executor track compressor blueprint keyed by `executor_id`; `HandleSliceBegin`, `HandleSliceEnd`, `HandleMark`, and `HandleFlows`; `edge_to_executor_map_` preserves executor lineage by edge id.
- Dependencies/integration: uses `TrackCompressor`, `SliceTracker`, `FlowTracker`, `ImportLogsTracker`, and primes pbzero decoders.
- Risks/study notes: many errors are soft and recorded via stats/import logs; marks must resolve executor via parent edge; edge IDs are reused as flow IDs and slice pairing cookies, so malformed/reused IDs can corrupt linkage.
