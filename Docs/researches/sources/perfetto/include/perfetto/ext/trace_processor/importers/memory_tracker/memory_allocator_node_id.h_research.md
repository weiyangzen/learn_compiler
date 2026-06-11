# Research: sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/memory_allocator_node_id.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/memory_allocator_node_id.h`
Small value type wrapping a `uint64_t` allocator node id, with ordering/comparison and hex-string conversion via `ToString()`. Integration role is stable map/set keying across raw and processed memory graph structures. Risk is only semantic: `0` is treated as empty, so callers must preserve that sentinel convention.
