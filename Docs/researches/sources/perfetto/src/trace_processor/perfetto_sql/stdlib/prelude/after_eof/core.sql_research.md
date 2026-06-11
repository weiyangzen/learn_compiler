# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/core.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/core.sql`
- Purpose: expose trace-global basics. `trace_metrics` wraps `_trace_metrics`; `trace_bounds` wraps `_trace_bounds` and comments steer users toward `trace_start()`/`trace_end()`. Integration: foundational read-only views for metrics discovery and trace boundary introspection. Risk: values are parser-populated elsewhere, so this file is only interface, not logic.
