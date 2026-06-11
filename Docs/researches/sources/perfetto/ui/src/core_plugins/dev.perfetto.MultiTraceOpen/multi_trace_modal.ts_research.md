# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/multi_trace_modal.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/multi_trace_modal.ts`
- Purpose: modal UI for selecting/analyzing multiple traces and choosing a future multi-trace mode.
- Important symbols/config: `MultiTraceModalShell` owns `MultiTraceController(new WasmTraceAnalyzer(), redrawModal)` and a `currentTab`; only “Synchronous Traces” can proceed, while “Cross-Machine” and “Trace Comparison” show blocking callouts linked to GitHub issues.
- Dependencies/integration/risks: uses many shared widgets, `AppImpl.instance.openTraceFromMultipleFiles`, modal redraw/close hooks, and trace status rendering via `getStatusInfo()`. Risks: unsupported tabs are UI-advertised but nonfunctional; the controller is recreated per modal instance; strings include emoji markers, unlike most code in this area.
