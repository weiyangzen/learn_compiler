# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/metadata.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/metadata.sql`
- Purpose: expose raw metadata rows as `metadata`. Important columns: `name`, `key_type`, typed values, `machine_id`, `trace_id`. Integration: base table for later trace-info and viz summary modules. Risk: this is raw multi-scope metadata, so downstream code must choose scope carefully rather than assume uniqueness per `name`.
