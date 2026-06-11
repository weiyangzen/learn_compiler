# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/traceinfo/metadata_for_primary_scope.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/traceinfo/metadata_for_primary_scope.sql`
- Purpose: materialize `_metadata_for_primary_scope`, picking one preferred metadata row per `name`. Implementation uses `row_number()` ordered to favor root trace/machine scope. Integration: produces stable “best value” metadata for consumers that do not want raw multi-scope rows. Risk: tie-breaking policy is embedded here and may not match every use case.
