# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/trace_errors.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/trace_errors.ts`
- Purpose: filtered view of trace-recording errors from `stats` (`severity='error' AND source='trace'`).
- Important symbols: `loadTraceErrorsData`, `TraceErrorsTab`.
- Dependencies: shared stats/category helpers and grid layout.
- Integration role: optional tab and overview drilldown for recorder-side failures.
- Study note: structurally mirrors `data_losses.ts`; only filter text and labels differ.
