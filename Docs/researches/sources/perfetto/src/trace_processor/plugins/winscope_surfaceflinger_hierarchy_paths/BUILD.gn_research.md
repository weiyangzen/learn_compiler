# Research: sources/perfetto/src/trace_processor/plugins/winscope_surfaceflinger_hierarchy_paths/BUILD.gn

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_surfaceflinger_hierarchy_paths/BUILD.gn`
Purpose: build definition for the SurfaceFlinger hierarchy-paths plugin and its generated table. Important config mirrors the previous plugin: winscope/sqlite asserts, generated `tables`, and a `source_set` depending on winscope importer, tables, dataframe/plugin/storage infrastructure, and SurfaceFlinger protos. Integration role is build-time packaging of a query helper plugin layered on top of imported SF snapshots. Risks/study: feature availability is tied to both winscope and SQLite support.
