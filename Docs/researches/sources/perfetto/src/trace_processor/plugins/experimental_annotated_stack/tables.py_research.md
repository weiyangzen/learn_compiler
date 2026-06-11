# Research: sources/perfetto/src/trace_processor/plugins/experimental_annotated_stack/tables.py

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_annotated_stack/tables.py`
Defines SQL table `experimental_annotated_callstack` with explicit non-implicit `id`, callsite/frame IDs, depth, parent, and string annotation. This schema makes annotation a per-callsite materialized property rather than a computed expression.
