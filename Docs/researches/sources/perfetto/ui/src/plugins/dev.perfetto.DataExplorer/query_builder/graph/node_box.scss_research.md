# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_box.scss

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_box.scss`
- Purpose: styling for compact graph node bodies and hover actions.
- Important configuration: `.pf-exp-node-box` base card styling, hover border/shadow, selected/invalid state modifiers, absolute-positioned `.pf-exp-node-box__actions`, reserved right padding on content, circular add button styling.
- Dependencies: imports `../common`; relies on shared CSS vars and classes like `.pf-exp-node`, `.pf-exp-node--selected`.
- Integration role: visual layer for `NodeBox` content inside `NodeGraph` nodes.
- Risks: selector mismatch appears possible near bottom: rules use `.pf-node-box` / `.pf-node-box__bottom-port` while most file uses `.pf-exp-node-box`; if no matching markup exists, bottom-port hover behavior may be dead CSS.
- Study notes: action buttons are hidden unless hovered/selected; content reserves space to avoid overlap with hover-only controls.
