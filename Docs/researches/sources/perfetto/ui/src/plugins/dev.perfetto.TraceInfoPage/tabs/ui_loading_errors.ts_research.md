# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/ui_loading_errors.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/ui_loading_errors.ts`
- Purpose: renders frontend-side loading errors captured in `trace.loadingErrors`.
- Important symbols: `UiLoadingErrorsData`, `UiLoadingErrorsTab`; summary card plus detailed numbered list.
- Dependencies: only UI widgets (`Section`, `Icon`, `Card`, `GridLayout`).
- Integration role: optional tab controlled entirely by existing `Trace` object state, not SQL.
- Study note: purely presentational; no lazy loading.
