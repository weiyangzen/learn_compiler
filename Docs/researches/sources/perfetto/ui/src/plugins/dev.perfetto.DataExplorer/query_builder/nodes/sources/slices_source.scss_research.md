# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/slices_source.scss

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/slices_source.scss`
- Purpose: styling for the built-in slices source node label/details presentation.
- Important selectors: `.pf-slice-source-label` with compact font and aligned label span, `.pf-slice-source-details` for lighter secondary text.
- Dependencies: imports shared `../../common` SCSS tokens/mixins.
- Integration role: supports source-node presentation rather than query behavior.
- Risks: nested `span` sizing is fixed to `6.25rem`, which may truncate or misalign translated/long labels.
- Study notes: this file is small and narrowly scoped; the styling matches a compact source-node card pattern.
