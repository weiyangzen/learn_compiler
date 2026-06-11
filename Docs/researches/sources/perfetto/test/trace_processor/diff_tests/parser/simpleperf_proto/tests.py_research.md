# Research: sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf_proto/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf_proto/tests.py`
- Purpose: parser tests for a `simpleperf_proto` input format built directly from synthetic records.
- Important symbols: `SimpleperfProto(records=[...])`, assertions over `thread`, `stack_profile_mapping/frame/callsite`, `cpu_profile_stack_sample`, and stdlib `cpu_profiling_summary_tree`.
- Dependencies/integration: uses a purpose-built generator API instead of fixture files, making record semantics explicit.
- Risks/study notes: good format-onboarding reference; tests cover empty files, threads, mappings, callchains, invalid `symbol_id`, multi-thread cases, and summary aggregation.
