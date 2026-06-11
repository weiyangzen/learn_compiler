# Research: sources/perfetto/ui/src/widgets/grid_layout.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/grid_layout.scss`
- Purpose: responsive CSS grid that auto-fits columns with a minimum width and shared gutter.
- Key symbols/config: `.pf-grid-layout`, `.pf-grid-layout-column`, `grid-template-columns: repeat(auto-fit, minmax(350px, 1fr))`, and word-break rules.
- Dependencies/integration: paired with `GridLayout` and `GridLayoutColumn`.
- Risks/study: minimum 350px columns can force single-column layouts earlier than expected on narrow containers.
