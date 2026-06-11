# Research: sources/perfetto/ui/src/components/widgets/sql/table/menus/cast_column_menu.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/menus/cast_column_menu.ts`
- Purpose: menu and wrapper type for reinterpreting/casting table columns to different Perfetto SQL types.
- Key symbols: `CASTS`, `CastColumn`, `renderCastColumnMenu()`, and use of `SqlExpression`/`underlyingSqlType()`.
- Integration: enables per-column UI casts in table state by replacing a column with a wrapped column whose rendering matches the chosen type.
- Risks / study notes: if underlying SQL storage types already match, the code skips emitting `CAST(...)` and only changes UI interpretation; this is efficient but means semantic reinterpretation is trusted to the caller rather than enforced by SQL.
