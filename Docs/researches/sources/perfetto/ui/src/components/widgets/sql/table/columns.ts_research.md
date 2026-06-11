# Research: sources/perfetto/ui/src/components/widgets/sql/table/columns.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/columns.ts`
- Purpose: converts raw SQL table definitions and type metadata into rich `TableColumn` objects with rendering, derived-column discovery, and context menus.
- Key symbols: `resolveTableDefinition()`, `createTableColumn()`, `StandardColumn`, `TimestampColumn`, `DurationColumn`, `IdColumn`, `ArgSetIdColumn`, `PrintArgsColumn`, and numerous specialized `*_IdColumn` factories.
- Integration: core table subsystem bridge between SQL metadata and UI widgets such as `Timestamp`, `DurationWidget`, `SchedRef`, `TrackEventRef`, process/thread details menus, and args expansion.
- Risks / study notes: many ID renderers cast bigint IDs through `Number`; `ArgColumn`/`PrintArgsColumn` rely on JSON payload conventions from `args` and `__intrinsic_arg_set_to_json`; `IdColumn.listDerivedColumns()` exposes join-derived columns lazily, which is powerful but schema-coupled.
