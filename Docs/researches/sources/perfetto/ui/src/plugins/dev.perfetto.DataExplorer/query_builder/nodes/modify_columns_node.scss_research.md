# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_node.scss

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_node.scss`
- Purpose: layout-only styling for modify-columns-adjacent UI, especially switch/if row composition and join-modal split-pane layout.
- Important selectors: `.pf-exp-switch-component`, `.pf-exp-if-component`, `.pf-exp-switch-case`, `.pf-exp-if-clause`, `.pf-join-modal-layout`, `.pf-join-modal-controls`, `.pf-join-modal-info`.
- Dependencies: CSS custom properties such as `--pf-color-border`; no TypeScript coupling is visible here.
- Integration role: gives the node editor predictable flexbox structure and a two-column modal with fixed controls width plus scrollable info panel.
- Risks: fixed widths/heights (`300px`, `400px`) may constrain long content or small viewports; this file does not contain responsive overrides.
- Study notes: comments indicate the form widgets themselves own spacing, so these classes intentionally provide only coarse structural layout.
