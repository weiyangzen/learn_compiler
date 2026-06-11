# Research: sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_table.scss

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_table.scss`
- Purpose: lightweight styling for pivot-table total row emphasis and indentation spacer.
- Key symbols: `.pf-pivot-table__total-values`, `.pf-pivot-table__cell--indent`.
- Integration: complements `pivot_table.ts` rendering of total rows and child indentation affordances.
- Risks / study notes: styling is intentionally minimal; most layout behavior comes from the shared `Grid` widget, not this SCSS.
