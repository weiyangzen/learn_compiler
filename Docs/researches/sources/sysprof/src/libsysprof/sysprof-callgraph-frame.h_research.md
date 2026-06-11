# Research: sources/sysprof/src/libsysprof/sysprof-callgraph-frame.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-callgraph-frame.h`
- Purpose: public API for per-node callgraph traversal and summarization.
- Important symbols/config: getters for symbol/augment, `is_leaf()`, async traceable listing, async category summarization.
- Dependencies/integration: consumers treat frames as list-model nodes produced by `SysprofCallgraph` or descendants views.
- Risks/study notes: augment accessors expose opaque caller-owned storage semantics defined by the callgraph builder.
