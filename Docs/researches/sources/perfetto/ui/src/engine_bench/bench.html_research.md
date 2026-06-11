# Research: sources/perfetto/ui/src/engine_bench/bench.html

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/engine_bench/bench.html`
- Purpose: standalone benchmark page shell for engine startup measurements.
- Important symbols/config: UI controls for `n`, `warmup`, cold-cache mode, status/results/log containers, and script include for `engine_bench_bundle.js`.
- Dependencies/integration: paired with `engine_bench/index.ts`; built only when engine benching is enabled.
- Risks/study notes: benchmark configuration is query-string driven and results are exposed on `window.__benchResults` for Playwright harvesting.
