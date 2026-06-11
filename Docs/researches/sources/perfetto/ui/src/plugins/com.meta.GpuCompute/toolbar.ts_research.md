# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/toolbar.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/toolbar.ts`
- Purpose: renders the GPU Compute toolbar: kernel selector, current/baseline metric card rows, tab strip, baseline toggle, and “View” popup.
- Important symbols: `KernelSelect` uses `onbeforeupdate` to avoid re-diffing large `<option>` lists; `trunc` limits long labels; local `TabStrip` renders summary/details/analysis tabs; exported `renderToolbar` is the main composition function; `InfoTab` is the allowed tab union.
- Dependencies/integration: relies on `GpuComputeContext` mutable state (`activeInfoTab`, `humanizeMetrics`, `terminologyId`, `analysisProviderHolder`), detail-layer types (`KernelLaunchOption`, `ToolbarInfo`), and shared widgets (`Popup`, `Button`, `Card`, `Switch`, `Select`).
- Behavior: baseline mode is driven externally via callbacks and only changes local tab state automatically when enabling baseline; terminology dropdown options come from `ctx.terminologyRegistry.getOptions()`.
- Risks: `onTabChange` casts arbitrary string keys to `InfoTab`; baseline label resolution is O(n) over the options array each render; state is mutated directly on `ctx`, so correctness depends on redraw discipline outside this file.
- Study notes: this file is the main stateful control surface for the GPU Compute tab even though most data comes from `details.ts`/summary components.
