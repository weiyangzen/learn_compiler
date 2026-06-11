# Research: sources/perfetto/src/trace_processor/importers/proto/proto_trace_reader.h

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_reader.h`
Defines `ProtoTraceReader` as the `ChunkedTraceReader` implementation for proto traces, exposing `Parse`, `OnPushDataToSorter`, and `OnEventsFullyExtracted`, plus a testing seam for remote clock offset calculation. The header shows the main state model: lazy per-sequence `PacketSequenceStateBuilder`, clock-resolution result enum, remote-reader map, ProtoVM integration, deferred packets, trace-config capture, and helper entrypoints for control-packet parsing. Study it to understand reader responsibilities and lifetime boundaries before diving into the `.cc`; the main risk surface is broad mutable state spread across sequencing, clock conversion, and per-machine forked contexts.
