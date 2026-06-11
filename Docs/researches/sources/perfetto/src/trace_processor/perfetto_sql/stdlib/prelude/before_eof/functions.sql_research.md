# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/functions.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/functions.sql`
- Purpose: SQL surface for intrinsic scalar functions. Symbols include regex/base64/demangle/time-conversion/math helpers, all `DELEGATES TO __intrinsic_*`. Integration: makes engine-provided behavior callable from Perfetto SQL modules. Risk/study note: behavior, edge cases, and performance are C++-defined; this file adds naming/docs, not implementation logic.
