# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/tabs/page_cache.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/tabs/page_cache.ts`
Purpose: build Memscope “Page Cache” tab charts and billboards from system counters. Important symbols are `buildPageCacheTimeSeries()`, `buildFileCacheBreakdownTimeSeries()`, `buildFileCacheActivityTimeSeries()`, `getPageCacheBillboards()`, and `renderPageCacheTab()`. Dependencies: `LineChartSvg`, `Billboard`, `Panel`, shared utils, and `SnapshotData`. Integration role: consumes `SnapshotData.systemCounters` already rate-normalized by `live_session.ts`. Risks/study notes: breakdown calculations derive `mappedDirty` proportionally from `Mapped * Dirty / fileCache`, which is a heuristic decomposition, not a raw kernel counter. Missing samples for any required counter at a timestamp cause that point to be skipped.
