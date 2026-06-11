# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard.ts`
- Purpose: main dashboard UI component for arranging charts/labels/dividers on a grid canvas, managing side panels, brushing filter chips, drag/resize interactions, and chart editing.
- Important symbols: `Dashboard` class; local panel state (`activePanel`, `editingChart`, `settings`); drag state (`draggingItemId`, `tempPositions`, `lastDragEndTime`); render helpers for add/data/linked/edit/settings panels, filter bar, chart cards, labels, dividers, and shared item wrapper.
- Dependencies/integration: consumes `DashboardItem`/`DashboardDataSource`/brush-filter helpers from `dashboard_registry.ts`, `DashboardChartView`, chart config/type helpers, numerous shared widgets, and Mithril redraw behavior.
- Behavior: grid sizing is derived from canvas width using a `ResizeObserver`; charts can be renamed, reassigned to another source, edited via popup/panel, resized with overlap checks, and dragged to nearest non-overlapping grid slots; brush filters are summarized and removable from a horizontal bar.
- Risks: heavy reliance on mutable component fields and redraw timing makes interaction state subtle; overlap logic treats adjacency as collision, which is intentional but easy to misread; direct mutation of `settings` and other fields relies on Mithril redraw side effects; drag logic reads latest attrs from `this.latestAttrs` to avoid stale closures.
- Study notes: this file is the orchestration layer; actual chart querying/rendering is delegated to `DashboardChartView`, and persistent layout semantics come from `dashboard_registry.ts`.
