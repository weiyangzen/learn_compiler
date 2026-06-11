# Research: sources/perfetto/src/trace_processor/metrics/sql/common/BUILD.gn

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/common/BUILD.gn`
- Purpose/config: defines `perfetto_sql_source_set("common")` with shared SQL helpers.
- Important symbols: sources are `clone_duration.sql` and `parent_slice.sql`; SQLite support asserted.
- Dependencies/integration: build manifest for common metric SQL.
- Risks/study notes: `parent_slice.sql` is empty in this subset, so the bundle includes a placeholder.
