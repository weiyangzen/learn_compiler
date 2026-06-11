# Research: sources/perfetto/test/trace_processor/diff_tests/parser/chrome/tests_v8.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/chrome/tests_v8.py`
Purpose: validates V8 parser deduplication, JIT code range consistency, and CPU-sample import from both protobuf and JSON fixtures. Important symbols are table metadata objects `V8_ISOLATE`, `V8_JS_SCRIPT`, `V8_JS_FUNCTION`, `V8_WASM_SCRIPT`, the helper `_no_duplicates_query`, and the `stack_trace.jit` / `stacks.cpu_profiling` modules. Dependencies include table schema introspection via `Alias` filtering and real V8 sample traces. Risk/study note: `_no_duplicates_query` is schema-driven, so column-set changes in the public table definitions will change the test query shape automatically.
