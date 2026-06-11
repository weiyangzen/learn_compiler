# Research: sources/perfetto/src/trace_processor/importers/proto/heap_graph_module.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/heap_graph_module.h`
Declares the heap graph importer module, its `ParseHeapGraph` helper, and EOF finalization hook. Integration role is dedicated routing of `TracePacket::heap_graph` into `HeapGraphTracker`. The header shows explicit dependence on packet timestamps and trusted packet sequence IDs for incremental profile assembly. Study note: this module owns no decoding state beyond `TraceProcessorContext*`; sequence/profile state is delegated to the tracker.
