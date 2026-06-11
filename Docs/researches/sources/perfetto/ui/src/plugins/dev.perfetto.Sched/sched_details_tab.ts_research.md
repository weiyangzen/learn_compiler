# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/sched_details_tab.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/sched_details_tab.ts`
Purpose: details panel for an individual CPU sched slice, including wakeup latency visualization and process/thread metadata. Important symbols: `SchedSliceDetailsPanel`, `load()`, `renderSchedLatencyInfo()`, `getProcessThreadDetails()`, and `goToThread()`. Dependencies/integration: queries sched/wakeup info through shared SQL helpers, renders shared widgets (`DetailsShell`, `Tree`, `Timestamp`, `DurationWidget`, `SqlRef`), and links back to related thread-state selections. Risks/study notes: the file header has a license-text typo (`size file`); latency text assumes wakeup and sched timestamps are present/ordered; process/thread display gracefully degrades when metadata is absent.
