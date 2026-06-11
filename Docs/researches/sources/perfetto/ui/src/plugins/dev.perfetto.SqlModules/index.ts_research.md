# Research: sources/perfetto/ui/src/plugins/dev.perfetto.SqlModules/index.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.SqlModules/index.ts`
- Purpose: plugin bootstrap for SQL-module documentation and “Open table...” command.
- Important symbols: deferred global `docs`; `SqlModulesPlugin.onActivate` preloads `stdlib_docs.json`; `onTraceLoad` instantiates `SqlModulesImpl` once docs resolve; command id `dev.perfetto.OpenSqlModulesTable`.
- Dependencies: Mithril redraw, `assetSrc`, `extensions.addLegacySqlTableTab`, `isTableEffectivelyDisabled`, zod schema from `sql_modules_impl.ts`.
- Integration role: exposes module/table metadata lazily to the trace session and provides an omnibox-based table opener with disabled-table annotation/confirmation.
- Risks: initialization is async and non-blocking; command can be invoked before `sqlModules` exists, producing an alert. `ensureInitialized()` is not called here, so data-availability checks remain opt-in.
