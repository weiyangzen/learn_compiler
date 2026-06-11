# Research: sources/perfetto/src/trace_processor/importers/proto/metadata_minimal_module.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/metadata_minimal_module.cc`
- Purpose: tokenizes a limited set of Chrome metadata packets directly into metadata rows without heavier parse-time behavior.
- Key symbols: `TokenizePacket`, `ParseChromeBenchmarkMetadata`, `ParseChromeMetadataPacket`, `chrome_metadata_count_`.
- Dependencies/integration: updates `MetadataTracker` and interns strings through `TraceStorage`; handles `chrome_metadata` and `chrome_benchmark_metadata` packet fields.
- Risks/study notes: Chrome instance disambiguation is ad hoc (`cr-a-`, `cr-b-`, etc.) per TODO; background tracing metadata is base64-stored and only lightly decoded; some parsed submessages are read but not surfaced further.
