# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stack_trace/jit.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stack_trace/jit.sql`
- Purpose: expose JIT code/frame mappings. Symbols: private views `_jit_code` and `_jit_frame`; `_jit_code` decodes `native_code_base64` and carries estimated lifetime boundaries. Integration: low-level substrate later reused by V8 JIT tables. Risk/study note: comments flag these as not yet public; delete time is explicitly an estimate, not exact.
