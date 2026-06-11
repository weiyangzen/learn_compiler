# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/trace_info_page.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/trace_info_page.ts`
- Purpose: top-level page component that loads all tab datasets, manages tab selection, and conditionally exposes tabs.
- Important symbols: `TraceInfoPage`, `AllTabData`, `loadAllData`, `getTabs`, `getTab`.
- Dependencies: all tab loaders/components, `TabStrip`, `EmptyState`, `isValidTabKey`.
- Integration role: orchestrates the entire `/info` page lifecycle and tab visibility policy.
- Risks: `loadAllData` awaits each loader sequentially, so total page load latency is additive. There is no error boundary; one failing loader can block `tabData` population for the whole page.
