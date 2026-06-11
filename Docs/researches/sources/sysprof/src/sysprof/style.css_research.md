# Research: sources/sysprof/src/sysprof/style.css

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof/style.css`
- Purpose: GTK CSS styling for custom widgets and views in the Sysprof UI.
- Important rules:
  - styles `progresscell`, `callgraphview`, `timeruler`, `timescrubber`, `flamegraph`, `timespanlayer`, task popovers, and session filter rows.
  - relies heavily on theme variables such as `--accent-bg-color`, `--border-color`, `--warning-color`, `--error-color`.
  - uses custom widget element names like `symbol.process`, `symbol.context-switch`, `timecode`, `informative`.
- Dependencies: GTK CSS engine and custom widget CSS node naming from the C widgets.
- Integration role: presentation layer for profiler-specific controls and visualizations.
- Risks: selectors are tightly coupled to widget node names/classes; upstream GTK CSS behavior changes could affect rendering.
- Study notes: callgraph-specific pill backgrounds encode semantic categories visually.
