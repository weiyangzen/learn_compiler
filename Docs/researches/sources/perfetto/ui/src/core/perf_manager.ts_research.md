# Research: sources/perfetto/ui/src/core/perf_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/perf_manager.ts`
- Purpose: toggles and renders the performance overlay, including RAF scheduler stats and per-container perf stats.
- Important symbols/config: `PerfManager.enabled`, `addContainer`, `renderPerfStats`, internal `PerfStatsUi`.
- Dependencies/integration: enables stats on the global `raf` scheduler and any registered `PerfStatsContainer`; uses Mithril and shared button/icon widgets.
- Risks/study notes: setter always calls `raf.setPerfStatsEnabled(true)` even when disabling, which looks suspicious because the passed `enabled` value is ignored for RAF stats. Overlay rendering is self-managed with its own `requestAnimationFrame` loop.
