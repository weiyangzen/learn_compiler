# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/heap_graph_stats.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/heap_graph_stats.sql`
Purpose: summarizes each heap dump and attaches contemporaneous process memory context. Key symbols: macro `_closest_value`, table `android_heap_graph_stats`; dependencies are `linux.memory.process`, `android.oom_adjuster`, and `android.memory.dmabuf_spans`. Integration role: bridges heap-dump internals with process uptime, OOM score, anon RSS+swap, and dmabuf RSS at roughly the dump timestamp. Risks/study: `_closest_value` will accept a future datapoint up to 500 ms away, so this is intentionally approximate time correlation.
