# Research: sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/perf_test.sql

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/perf_test.sql`
- Purpose: SQL emulation of `simpleperf report --print-event-count`.
- Important symbols: counter delta computation via `LAG`, join of `counter` deltas to `perf_sample` by `(ts, perf_session_id, cpu)`, symbol fallback formatting using mapping basename plus `rel_pc`.
- Dependencies/integration: used by simpleperf parser tests over `perf.data`.
- Risks/study notes: assumes counter values are cumulative and sample timestamps line up exactly with counter timestamps.
