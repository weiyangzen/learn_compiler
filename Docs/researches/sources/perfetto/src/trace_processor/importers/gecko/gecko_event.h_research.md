# Research: sources/perfetto/src/trace_processor/importers/gecko/gecko_event.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/gecko/gecko_event.h`
- Purpose: defines the sorter payload type for Gecko import.
- Important symbols: `GeckoEvent` variant over `ThreadMetadata`, `StackSample`, and `Marker`; `MarkerPhase` wire-format enum; marker raw JSON payload fields.
- Dependencies: `StringPool::Id`, profiler table ids, `std::variant`, heap storage for marker JSON.
- Integration role: stable event boundary between tokenizer and parser.
- Risks: marker payload is copied as raw bytes and flattened later, so large marker data can increase memory pressure; `MarkerPhase` values must remain aligned with Firefox wire format.
