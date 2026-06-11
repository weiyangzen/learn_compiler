# Research: sources/perfetto/ui/src/plugins/dev.perfetto.MetricsPage/index.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.MetricsPage/index.ts`
Purpose: plugin entrypoint that adds a `/metrics` page and sidebar item for the current trace. Important symbols are plugin `id` and the `onTraceLoad` registration of page/sidebar entries. Dependencies: `MetricsPage` component and Perfetto trace page/sidebar APIs. Integration role: lightweight shell around the larger metrics UI. Risk/study note: there is no conditional availability; the page appears for any loaded trace.
