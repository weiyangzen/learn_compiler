# Research: sources/perfetto/src/trace_processor/importers/proto/memory_tracker_snapshot_parser.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/memory_tracker_snapshot_parser.h`
- Purpose: declares the snapshot parser and its recursive table-emission helpers.
- Key symbols: `RawMemoryNodeMap`, `IdNodeMap`, `ReadProtoSnapshot`, `GenerateGraph`, `EmitRows`, `EmitNode`, `GenerateGraphFromRawNodesAndEmitRows`.
- Dependencies/integration: binds graph-processor outputs to `TraceStorage` memory snapshot tables and process/track infrastructure.
- Risks/study notes: contains a `ChildNode` helper that is unused in the visible `.cc`, suggesting legacy/refactor residue; stateful members mean call ordering matters.
