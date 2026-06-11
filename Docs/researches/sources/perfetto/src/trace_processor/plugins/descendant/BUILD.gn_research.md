# Research: sources/perfetto/src/trace_processor/plugins/descendant/BUILD.gn

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/descendant/BUILD.gn`
Builds the `descendant` plugin plus a dedicated unittest target. Dependencies pull in slice/dataframe/storage tables and explicitly depend on the `ancestor` plugin/tables, showing this feature is part of the slice-relationship family.
