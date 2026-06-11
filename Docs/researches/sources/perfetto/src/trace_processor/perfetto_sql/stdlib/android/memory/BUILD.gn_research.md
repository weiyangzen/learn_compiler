# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/BUILD.gn

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/BUILD.gn`
Purpose: declares the `memory` Perfetto SQL source set. Key configuration: `perfetto_sql_source_set("memory")`, deps on `heap_graph` and `heap_profile`, sources `dmabuf.sql`, `dmabuf_spans.sql`, `lmk.sql`, `memory_breakdown.sql`, `process.sql`. Integration role: this is the build-time composition point that makes Android memory stdlib modules available together. Risks/study: dependency ordering matters for included submodules, so this file is the map for what “memory” exports.
