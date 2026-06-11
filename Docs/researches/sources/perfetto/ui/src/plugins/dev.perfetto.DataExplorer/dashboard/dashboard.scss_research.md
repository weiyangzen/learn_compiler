# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard.scss

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard.scss`
- Purpose: stylesheet for the Data Explorer dashboard canvas, side panels, filter bar, draggable/resizable chart cards, divider rows, and settings UI.
- Important symbols/configuration: root `.pf-dashboard`; CSS variables `--pf-grid-cell-size` and `--pf-grid-margin-px` define the snap grid; includes variants like `__canvas--no-dots`, `__chart--dragging`, and `__divider--dragging`.
- Dependencies/integration: imported by the dashboard feature elsewhere; relies on theme variables and shared widget class names (`.pf-icon`, `.pf-button`, resize-handle classes).
- Risks: many layout assumptions are tightly coupled to `dashboard.ts` inline positioning math, especially divider height, grid background alignment, and side-panel widths.
- Study notes: this file is essential to understanding the dashboard UX because much of the behavior is visual-state-driven rather than component-state-driven.
