# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/profile_page.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/profile_page.ts`
Purpose: render active/stopping heap-profile UI, including recording metadata, billboards for process memory deltas, and a stacked breakdown chart. Important symbols are `ProfilePage`, `formatElapsed()`, `renderBillboards()`, `xRange()`, and `renderBreakdownChart()`. Dependencies: chart SVG component, Memscope `Billboard`/`ProgressBar`, format helpers, buttons/icons/stack. Integration role: dashboard passes live chart data and callbacks from `LiveSession` profile control methods. Risks/study notes: `ProfilePageAttrs.state` excludes `'error'`, while `ProfileSession` can enter that state; `dashboard.ts` currently casts the broader state into a narrower union, so error-state rendering is not explicitly modeled here.
