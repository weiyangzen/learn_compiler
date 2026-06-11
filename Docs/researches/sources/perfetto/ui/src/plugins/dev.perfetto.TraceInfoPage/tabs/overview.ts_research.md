# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/overview.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/overview.ts`
- Purpose: main summary tab aggregating trace health, metadata, and system info into cards/callouts.
- Important symbols: `loadOverviewData`, `OverviewTab`; helper builders `createStatusCards`, `createTraceMetrics`, `createSystemInfoMetrics`; clickable status cards route into deeper tabs via `onTabChange`.
- Dependencies: `stats`, `metadata`, `sched`; widgets `Card`, `GridLayout`, `Tooltip`, `Callout`, `EmptyState`; formatting helpers `formatDuration`, `formatFileSize`.
- Integration role: first tab and landing view for `/info`, also controls navigation to error tabs.
- Risks: one SQL query pulls many independent subqueries; if any referenced table/module is unavailable, the whole overview load could fail. `traceCount`/`machineCount` are from `metadata`, not authoritative session containers.
