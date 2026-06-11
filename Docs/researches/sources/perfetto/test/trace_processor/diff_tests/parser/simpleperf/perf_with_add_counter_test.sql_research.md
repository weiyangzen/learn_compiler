# Research: sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/perf_with_add_counter_test.sql

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/perf_with_add_counter_test.sql`
- Purpose: variant of simpleperf report SQL for traces with extra follower counters.
- Important symbols: `named_counter` CTE separates `cpu-cycles`, `instructions`, and `others`, then aggregates by stack/sample identity.
- Dependencies/integration: used against `perf_with_add_counter.data`.
- Risks/study notes: explicitly guards against unexpected counters through the `others` column, which makes parser regressions visible.
