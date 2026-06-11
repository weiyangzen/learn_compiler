# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/dashboard.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/dashboard.ts`
Purpose: main live dashboard controller that switches among tabs, displays session controls, and overlays heap-profile mode. Important symbols are `Dashboard`, tab union `Tab`, `buildProcessMemoryBreakdown()`, `renderSnapshotStats()`, and `renderProfilePage()`. Dependencies include `LiveSession`, several tab renderers, line chart types, widgets, and `ProfilePage`; it also uses `GateDetector` to pause polling when hidden. Integration role: central consumer of `LiveSession` state, including stop/disconnect actions and opening the last live trace buffer. Risks/study notes: `profileBaseline` is captured once from first chart data after entering profile mode and manually reset on stop/cancel; if profile restarts without reset elsewhere, deltas would drift. `buildProcessMemoryBreakdown()` resolves `pid` back to `upid` by linear search through `processInfo`.
