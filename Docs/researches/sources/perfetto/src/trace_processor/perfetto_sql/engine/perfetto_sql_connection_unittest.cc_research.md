# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection_unittest.cc

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection_unittest.cc`
Purpose: smoke/regression tests for PerfettoSQL connection behavior, especially parser/execution semantics and include handling.

- Important coverage areas:
  - SQL-defined scalar functions, table functions, replace/duplicate behavior.
  - `CREATE PERFETTO TABLE`/`VIEW`, schema validation, type mismatch, empty/null column handling, drop behavior.
  - Macros and macro replacement.
  - Include semantics: wildcard/module include, poisoning, retry behavior, traceback preservation, cycle detection, package re-registration guards.
  - Delegating function error cases.
  - Package-prefix behavior via `sql_modules::IsPackagePrefixOf` and `FindPackageForModule`.
- Dependencies: gTest/gMock, status matchers, `SqlSource`, `sql_modules`, and `PerfettoSqlConnection`.
- Integration role: documents intended user-visible errors and guards many subtle control-flow rules added in the engine/database layers.
- Risks:
  - Tests are mostly smoke tests; they do not prove concurrency behavior of `TryClaimInclude`.
  - They validate messages with substrings/endings, so wording is part of compatibility pressure.
- Study notes: `CreateTestPackage` uses `string_view` bodies backed by static string literals; that lifetime requirement is explicitly called out.
