# Research: sources/perfetto/ui/src/plugins/dev.perfetto.SqlModules/sql_modules_impl.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.SqlModules/sql_modules_impl.ts`
- Purpose: concrete implementation that parses JSON docs, exposes SQL-module metadata objects, and computes disabled modules/tables via runtime data checks.
- Important symbols: `runDataCheck`; `SqlModulesImpl` with `ensureInitialized`, dependency-propagation logic, `disabledModules/disabledTables/tablesWithChecks`; object wrappers `StdlibPackageImpl`, `StdlibModuleImpl`, `SqlTableImpl`, etc.; zod schemas ending in `SQL_MODULES_DOCS_SCHEMA`.
- Dependencies: zod, `Trace.engine`, SQL-type parsing via `parsePerfettoSqlTypeFromString`, `unwrapResult`, `createTableColumn`.
- Integration role: bridges static `stdlib_docs.json` into UI-usable table definitions and availability status; module-level checks propagate through `includes`, table-level checks give finer granularity.
- Risks: `computeDisabledModules` runs all checks sequentially, which can be slow on large docs sets. Failed data-check SQL is treated as “no data”, so malformed checks look identical to absent data. `getSqlTableDefinition` always imports `includeKey`, even for prelude modules where tables were created with `neededInclude = undefined`.
