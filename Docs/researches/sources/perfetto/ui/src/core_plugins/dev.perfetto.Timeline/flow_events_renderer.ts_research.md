# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/flow_events_renderer.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/flow_events_renderer.ts`
- Purpose: canvas overlay renderer for connected/selected flow arrows across timeline tracks and groups.
- Important symbols/config: `renderFlows()` computes per-track vertical bounds, determines highlight/focus styling, filters by viewport, resolves endpoints via `getConnectionTarget()`, and draws via `drawBezierArrow`; category visibility uses `ALL_CATEGORIES` and `getFlowCategories`.
- Dependencies/integration/risks: depends on geometry helpers, time scaling, `TraceImpl.flows`, `TrackNode` tree navigation, and optional track-renderer slice bounds. Risks: rendering is O(number of connected + selected flows) each paint; missing track/slice geometry falls back to coarser anchors; selected-flow visibility is category-driven but connected flows are always rendered.
