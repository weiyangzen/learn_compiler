# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/tabs/system.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/tabs/system.ts`
Purpose: render overall system memory partitioning and top-level memory billboards from `/proc/meminfo` plus optional DMA heap data. Important symbols are `buildSystemTimeSeries()`, `buildSystemBillboards()`, and `renderSystemTab()`. Dependencies: `LineChartSvg`, `Panel`, `Billboard`, `Stack`, and shared KB helpers. Integration role: provides the system-wide complement to the per-process tab using `SnapshotData.systemCounters`. Risks/study notes: chart construction forward-fills “last known” values across timestamps from different counters, which is useful for alignment but means per-point totals can mix samples collected at slightly different times.
