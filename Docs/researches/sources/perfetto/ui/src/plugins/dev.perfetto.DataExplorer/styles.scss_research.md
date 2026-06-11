# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/styles.scss

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/styles.scss`
- Purpose: aggregate and define Data Explorer styling for layout, documentation rendering, charts, group nodes, and embedded graph previews.
- Important configuration:
  imports `builder.scss`, `results_panel.scss`, `dashboard.scss`;
  top-level namespace `.pf-data-explorer`;
  chart/grid/card class families;
  group-node visuals under `.pf-node.pf-node--group`.
- Dependencies: assumes Perfetto CSS variables and widget class names (`pf-tabs__content`, `pf-resize-handle`, `pf-form`, `pf-node-header`, etc.).
- Integration role: establishes the plugin’s layout contract and several component-specific overrides that code in `widgets.ts` and dashboard/chart views rely on.
- Risks:
  many selectors couple tightly to third-party/internal widget DOM structure.
  `:has(.pf-node--group)` may have browser support/perf implications depending on target environment.
  large stylesheet centralizes many concerns, so refactors in one UI area may cause unrelated regressions.
- Study notes: comments are high-signal here, especially around tab-content sizing, chart width specificity, and why flex lines must not stretch.
