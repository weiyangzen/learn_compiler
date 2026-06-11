# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/stats.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/stats.sql`
- Purpose: expose parser/import diagnostic stats as `stats`. Important fields: `name`, numeric `key`, `idx`, `severity`, `source`, `value`, `description`, plus trace/machine scoping. Integration: feeds trace import logs and traced latency tables. Risk: same stat name can appear with multiple scopes and indexes; callers must group correctly.
