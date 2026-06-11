# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/aggregation_node.scss

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/aggregation_node.scss`
Purpose: styling for aggregation node details text.

Important symbols/configuration:
- Imports `../common`.
- `.pf-aggregation-node-details` adds top padding, small font, and lighter text color.

Dependencies:
- Shared SCSS variables/mixins from `../common`.

Integration role:
- Styles the `nodeDetails()` output from `AggregationNode`.

Risks:
- No code-path risk; purely presentation.

Study notes:
- Styling implies node-details text is intentionally compact and secondary to editor controls.
