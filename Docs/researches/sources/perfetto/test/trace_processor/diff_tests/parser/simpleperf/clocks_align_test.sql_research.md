# Research: sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/clocks_align_test.sql

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/clocks_align_test.sql`
- Purpose: verifies timestamp alignment between `perf_sample` data and slice stacks inside a combined archive trace.
- Important symbols: `INCLUDE PERFETTO MODULE slices.stack`, `SPAN_JOIN`, intermediate `slice_stack` and `perf_stack` tables, recursive callsite reconstruction, final `misaligned_count`.
- Dependencies/integration: consumes `perf_sample`, `slice_with_stack_id`, `stack_profile_symbol/frame/callsite`.
- Risks/study notes: sophisticated SQL; normalizes symbol names and inlines to compare whole stacks, so it is a strong end-to-end alignment check.
