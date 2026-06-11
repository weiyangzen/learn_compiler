# Research: sources/perfetto/ui/src/plugins/dev.perfetto.SqlModules/sql_modules.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.SqlModules/sql_modules.ts`
- Purpose: type/interface surface for SQL module/package/table/function metadata plus availability semantics.
- Important symbols: `SqlModules`, `SqlPackage`, `SqlModule`, `SqlTable`, `SqlFunction`, `SqlTableFunction`, `SqlMacro`, `SqlColumn`, `SqlArgument`, `TableAndColumn`; helper `isTableEffectivelyDisabled`.
- Dependencies: SQL-table UI types (`TableColumn`, `SqlTableDefinition`) and `PerfettoSqlType`.
- Integration role: shared contract between plugin consumers and `SqlModulesImpl`.
- Risks: `tablePassedDataCheck` is optional, so callers must preserve fallback logic; helper returns `false` when table’s module is unknown because `module !== undefined` is required.
