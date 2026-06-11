# Research: sources/perfetto/ui/src/components/widgets/query_history.scss

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/query_history.scss`
- Purpose: styles the query history panel, sticky header, item hover behavior, and per-item action buttons.
- Key symbols: `.pf-query-history__header`, `__item`, `__item-buttons`, hover overlay text `"Doubleclick to re-run"`.
- Integration: paired with `query_history.ts`; uses theme CSS vars and a `color_hover()` helper from the wider style system.
- Risks / study notes: hover-only visibility for buttons may be poor on touch devices; sticky buttons inside scrollable items can create odd overlay behavior.
