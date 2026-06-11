# Research: sources/perfetto/ui/src/widgets/nodegraph.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/nodegraph.scss`
- Purpose: full presentation layer for the node-graph canvas, nodes, ports, connections, labels, docking, selection, and controls.
- Key styling/config: `.pf-canvas` sets grab/pan behavior and dot-grid background; `.pf-node-wrapper` handles positioned chains and dragging transitions; `.pf-port`, `.pf-connection`, `.pf-selection-rect`, `.pf-label` encode interaction states.
- Integration: tightly coupled to DOM classes emitted by `nodegraph.ts`, including inline CSS vars like `--pf-node-hue`.
- Risks/study notes: many visual states depend on exact class combinations (`pf-invalid`, `pf-dock-target`, `pf-docked-child`); selector `[style*="--pf-node-hue"]` is fragile but intentionally used to gate hue styling.
