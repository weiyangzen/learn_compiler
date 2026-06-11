# Research: sources/perfetto/gn/perfetto_sql.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_sql.gni`
Templates for SQL asset aggregation: `perfetto_sql_source_set` stores source-file metadata, while `perfetto_amalgamated_sql_header` converts an input list into an embedded C++ header via `gen_amalgamated_sql.py` and can optionally generate JSON docs. Dependencies and metadata are generator-facing; integration role is bundling SQL standard library content into compiled artifacts. Study note: the pattern mirrors other blob-generation templates and is sensitive to correct source-list propagation.
