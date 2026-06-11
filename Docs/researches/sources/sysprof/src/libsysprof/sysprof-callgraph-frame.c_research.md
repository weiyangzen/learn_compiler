# Research: sources/sysprof/src/libsysprof/sysprof-callgraph-frame.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-callgraph-frame.c`
- Purpose: public-facing wrapper around a callgraph node, exposing symbol/category/children and async queries for traceables and category summaries.
- Important symbols/config: implements `GListModel`; `list_traceables_async()` delegates to `sysprof_callgraph_list_traceables_for_node_async()`, while `summarize_async()` counts inherited categories from top-level descendant nodes.
- Dependencies/integration: tightly coupled to internal `SysprofCallgraphNode`, category summary objects, and document bitset indices.
- Risks/study notes: uses weak pointer to the parent callgraph, so many getters return `NULL` after callgraph disposal; summarization excludes `PRESENTATION` and only counts top-level descendant samples.
