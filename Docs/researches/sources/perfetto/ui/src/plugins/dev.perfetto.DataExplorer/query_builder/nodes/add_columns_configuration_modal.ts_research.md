# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_configuration_modal.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_configuration_modal.ts`
- Purpose: modal UI for configuring `AddColumns` when a secondary join source is already connected.
- Important symbols: `AddColumnsConfigurationModalAttrs`, `AddColumnsConfigurationModal`.
- Dependencies: Mithril, `Callout`, `Form`/`FormSection`, `IssueList`, `OutlinedField`, `JoinSourceCard`, `ColumnInfo`.
- Integration role: specialized configuration surface that selects left/right join columns and which right-side columns to project, including aliasing and conflict reporting.
- Risks: validation is presentation-driven from callbacks (`getJoinColumnErrors`), so correctness depends on caller-supplied logic. It assumes `rightCols[index]` is stable when mapping UI callbacks back to column names.
- Study notes: the right/source card gets synthetic `checked` and `alias` state derived from `selectedColumns` plus `columnAliases`; primary/source columns are all considered checked for conflict detection.
