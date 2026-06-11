# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/join_widgets.scss

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/join_widgets.scss`
- Purpose: styles join-related configuration UIs: dual-card selectors, previews, modal layouts, column lists, and compact condition displays.
- Important configuration: container-query-based two-column collapse at 500px, wide join modal bounds, list scrolling, monospace column/code styling, alias row layouts.
- Dependencies: imports `./common`; relies on shared theme variables and widget class names.
- Integration role: shared styling for join configuration components and join-like widgets reused by add-columns/filter-during flows.
- Risks: file contains some overlap with general node-detail join styles (`.pf-exp-join-condition`, `.pf-exp-join-equals`) that may duplicate definitions elsewhere.
- Study notes: layout choices favor dense but responsive side-by-side comparison of left/right sources.
