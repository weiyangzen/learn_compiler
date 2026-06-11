# Research: sources/perfetto/src/trace_processor/importers/proto/heap_graph_module.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/heap_graph_module.cc`
Implements parsing of heap graph trace packets and forwards normalized objects/types/field names/location names/roots into `HeapGraphTracker`. Key logic includes `ForEachVarInt` to transparently handle packed vs unpacked repeated varints, delta decoding of object IDs/heap types, validation of reference field/object count alignment, and EOF-time finalization via `FinalizeProfile`/`FinalizeAllProfiles`. Dependencies are `HeapGraphTracker`, process/stats trackers, heap graph/profile pbzero schemas, and trace storage tables. Risks: malformed packet handling is partial and stat-based; the parser stops or skips depending on where corruption is detected; comments note legacy field naming mismatches like `reference_field_id_base` actually basing object IDs.
