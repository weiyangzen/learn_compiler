# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_box.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_box.ts`
- Purpose: renders the inner contents of a graph node: details view, add-child popup, and warning icon.
- Important symbols: `NodeBoxAttrs`, `renderWarningIcon`, `renderAddButton`, `renderDetailsView`, `NodeBox`.
- Dependencies: Mithril, shared menus/icons, `buildMenuItems`, `nodeRegistry`, `QueryNode.context.issues`, `NodeDetailsContent`.
- Integration role: plugged into `graph.ts` as each node’s `content`; keeps per-node add-menu behavior consistent with graph-level menus.
- Risks: menu section construction duplicates logic from `graph.ts` (`buildAddMenuItems`), so future menu taxonomy changes must be updated in two places.
- Study notes: warnings come from `node.context.issues.getTitle()` and only show if `hasIssues()` is true.
