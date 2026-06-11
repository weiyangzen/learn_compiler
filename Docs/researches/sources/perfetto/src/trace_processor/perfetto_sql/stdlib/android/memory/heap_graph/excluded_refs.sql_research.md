# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/excluded_refs.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/excluded_refs.sql`
Purpose: identifies heap references that should be ignored for reachability/dominator analysis. Key symbols: `_ref_type_ids`, `_excluded_refs`; inputs are `heap_graph_class`, `heap_graph_object`, and `heap_graph_reference`. Integration role: centralizes exclusion of `java.lang.ref.Reference.referent` edges for weak/finalizer/phantom references. Risks/study: exclusion is type- and field-name-specific, so any schema/name mismatch would silently change graph connectivity.
