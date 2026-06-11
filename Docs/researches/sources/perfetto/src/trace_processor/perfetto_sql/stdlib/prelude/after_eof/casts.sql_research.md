# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/casts.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/casts.sql`
- Purpose: tiny casting macro layer. Symbols: `cast_int`, `cast_double`, `cast_string`, all returning `CAST(... AS INT/REAL/TEXT)`. Integration: widely reused helper macros that keep Perfetto SQL call sites uniform. Risk/study note: comments show formatting sensitivity around `TEXT` vs `STRING`; behavior is straightforward but parser/formatter interactions matter.
