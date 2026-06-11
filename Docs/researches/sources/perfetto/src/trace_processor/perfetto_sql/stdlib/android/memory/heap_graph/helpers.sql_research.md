# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/helpers.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/helpers.sql`
Purpose: provides reusable path-hash and class-tree conversion macros for heap-graph trees. Key symbols: `_heap_graph_type_path_hash`, `_heap_graph_path_hash_aggregate`, `_heap_graph_path_hashes_to_class_tree`; dependency is `graphs.scan`. Integration role: these helpers are foundational plumbing for both shortest-path and dominator-based class-tree modules. Risks/study: path hashing bakes in `upid`, `graph_sample_ts`, `type_id`, `root_type`, and `heap_type`; the final macro assumes a real Perfetto table input because it relies on `_auto_id`.
