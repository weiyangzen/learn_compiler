# Research: sources/perfetto/ui/src/engine_bench/bench.test.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/engine_bench/bench.test.ts`
- Purpose: Playwright harness that drives the benchmark page and prints structured results.
- Important symbols/config: env gates `PERFETTO_BENCH`, `PERFETTO_BENCH_N`, `PERFETTO_BENCH_WARMUP`, `PERFETTO_BENCH_COLD`; `BenchResults`/`PhaseStats` types; test timeout 5 minutes.
- Dependencies/integration: requires the benchmark page/assets to exist in the built UI and runs against `/engine_bench.html`.
- Risks/study notes: skipped by default, so regressions in bench plumbing can go unnoticed. The assertion only checks sample count; interpretation of summary values is left to external consumers.
