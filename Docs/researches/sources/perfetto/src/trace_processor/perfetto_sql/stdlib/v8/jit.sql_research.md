# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/v8/jit.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/v8/jit.sql`
- Purpose: expose V8 isolate/script/function/JIT-code metadata. Symbols: public-ish `v8_isolate`, `v8_js_script`, `v8_wasm_script`, `v8_js_function` plus private `_v8_js_code`, `_v8_internal_code`, `_v8_wasm_code`, `_v8_regexp_code`; several decode base64 blobs. Integration: maps trace-side V8 JIT events to code objects/functions/scripts. Risks/study notes: many code views remain intentionally private; comments note V8 code movement/deletion complexity, while this file itself mostly surfaces raw imported state.
