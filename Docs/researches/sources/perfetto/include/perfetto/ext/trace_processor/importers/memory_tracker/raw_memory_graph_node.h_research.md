# Research: sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/raw_memory_graph_node.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/raw_memory_graph_node.h`
Raw user-land memory node model before graph processing. Important symbols are `LevelOfDetail`, weak-node `Flags`, nested `MemoryNodeEntry`, standard `"size"`/`"object_count"` names and `"bytes"`/`"objects"` units, plus `absolute_name`, `entries`, and `id`. Integration role is producer/importer-facing input data; risks are loose stringly-typed entry conventions and the requirement that repeated `absolute_name` values keep a consistent id.
