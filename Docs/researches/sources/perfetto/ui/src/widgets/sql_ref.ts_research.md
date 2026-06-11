# Research: sources/perfetto/ui/src/widgets/sql_ref.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/sql_ref.ts`
- Purpose: renders a table-row reference with popup actions for copying the row ID or a SQL query.
- Key symbols: `SqlRefAttrs {table, id?, idColumnName?, additionalMenuItems?}`.
- Dependencies/integration: builds on `Anchor`, `PopupMenu`, `MenuItem`, `copyToClipboard`, and semantic `Icons`.
- Risks/study notes: SQL text is interpolated directly for clipboard convenience, not escaped; when `id` is absent, popup features disappear and plain `table[Unknown]` text is shown.
