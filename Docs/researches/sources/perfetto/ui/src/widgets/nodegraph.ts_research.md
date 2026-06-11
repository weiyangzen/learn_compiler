# Research: sources/perfetto/ui/src/widgets/nodegraph.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/nodegraph.ts`
- Purpose: interactive node-graph widget with dragging, panning/zooming, connection drawing, docking chains, labels, selection rectangle, auto-layout, and public imperative API.
- Key symbols: data model types `Node`, `DockedNode`, `Connection`, `Label`, `NodePort`; `CanvasState` holds transient interaction state; `NodeGraphApi` exposes `autoLayout`, `recenter`, `findPlacementForNode`, `panBy`, `zoomBy`, `resetZoom`.
- Dependencies/integration: Mithril component factory plus imperative DOM/SVG work; uses `Button`, `PopupMenu`, `Icon`, `classNames`, `assertExists`, `shortUuid`; relies heavily on DOM measurements (`getBoundingClientRect`) and scoped queries under `canvasElement`.
- Important implementation: `renderConnections()` imperatively mounts SVG paths and unique arrowhead markers; dragging is batched via temp position maps and callbacks only on pointer-up; docking/undocking chain behavior is encoded in `next`, `canDockTop`, `canDockBottom`.
- Risks/study notes: behavior is DOM-measurement-driven, so hidden/offscreen rendering or layout changes can affect hit testing/autofit; `findPlacementForNodeApi` renders temporary DOM to measure size; selection/deletion mixes nodes and labels in one ID namespace, so collisions would be problematic; no visible tests here for the dense interaction matrix.
