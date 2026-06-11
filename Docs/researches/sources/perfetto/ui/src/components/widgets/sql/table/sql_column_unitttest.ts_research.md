# Research: sources/perfetto/ui/src/components/widgets/sql/table/sql_column_unitttest.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/sql_column_unitttest.ts`
- Purpose: verifies `sqlColumnId` canonicalization across plain columns, nested joins, simplified `id` joins, and expressions.
- Important symbols: exercises both explicit and implicit `SqlExpression` IDs and join formatting edge cases like eliding `z=z` to `z`.
- Dependencies/integration: focused purely on `sql_column.ts` identity formatting.
- Risks/study notes: filename has a visible typo (`unitttest`); tests anchor current string formatting, so any future refactor of ID rendering would ripple into selection/sort/alias behavior.
