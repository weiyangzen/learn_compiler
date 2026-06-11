# Research: sources/perfetto/ui/src/plugins/dev.perfetto.AggregationBenchmark/benchmark_tab.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregationBenchmark/benchmark_tab.ts`
- Purpose: area-selection tab UI that triggers and displays aggregation benchmark results.
- Important symbols: `formatApproach`, `formatMs`, `BenchmarkTable`, and exported `createBenchmarkTab`.
- Dependencies/integration: uses `AsyncLimiter` to serialize benchmark runs, `AreaSelectionTab` API, `runBenchmarks`, and UI widgets (`Button`, `EmptyState`, `Spinner`).
- Behavior: resets cached results when the area selection changes; renders one of three states: prompt to run, loading spinner, or results table.
- Risks: `isLoading` and `results` are plain closure variables, so correctness depends on redraws caused by the limiter/task completion path; benchmark is run against `selection.tracks` only, not time range.
- Study notes: tab is intentionally lightweight; benchmarking logic is fully delegated to `benchmark.ts`.
