# Research: sources/perfetto/src/trace_processor/sqlite/sqlite_utils.cc

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/sqlite_utils.cc`
- Purpose: implements SQLite argument/type utilities, schema inspection helpers, and friendly error construction.
- Important symbols: internal `ToExpectedTypesString`, `SqliteTypeToSqlValueType`, `InvalidArgumentTypeError`, `ExtractArgument`, `GetColumnsForTable`, `SqliteTypeToFriendlyString`, `CheckArgCount`, `ExtractStringArg`, `TypeCheckSqliteValue`, `MissingArgumentError`, and `ToInvalidArgumentError`.
- Dependencies: SQLite, Perfetto `SqlValue`, `base::Status/StatusOr`, string helpers, and RAII statement wrapper.
- Integration role: shared support layer for SQLite function/vtab code needing argument validation and table schema introspection.
- Risks: `GetColumnsForTable` maps only a curated set of SQLite type names; unknown or custom affinities fail hard. It uses string interpolation into `pragma_table_info("%s")`, which is controlled here by truncation and quote wrapping but still worth scrutinizing if table names become user-derived.
- Study notes: the utilities are opinionated toward Perfetto’s `SqlValue` type system, not generic SQLite affinity semantics.
