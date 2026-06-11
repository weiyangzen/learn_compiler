# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/class_relationship.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/class_relationship.sql`
Purpose: finds all descendant classes of a supplied ancestor set using superclass edges. Key symbols: macro `android_heap_graph_class_find_descendants`; dependency is `graphs.scan`. Integration role: gives reusable class-hierarchy traversal for other heap-graph analyses or ad hoc queries. Risks/study: only models direct `superclass_id` relationships, not interface or composition relationships.
