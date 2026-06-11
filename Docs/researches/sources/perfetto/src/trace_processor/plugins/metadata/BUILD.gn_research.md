# Research: sources/perfetto/src/trace_processor/plugins/metadata/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/metadata/BUILD.gn`
Build file for metadata lookup plugin. Links SQLite, base/plugin infrastructure, storage, generated tables, and trace processor types. Integration role: packages metadata extraction helpers over `TraceStorage`. Study note: dependence on tables rather than dataframe builders suggests point lookups via generated cursors.
