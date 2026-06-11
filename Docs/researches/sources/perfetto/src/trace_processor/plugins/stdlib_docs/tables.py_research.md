# Research: sources/perfetto/src/trace_processor/plugins/stdlib_docs/tables.py

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/stdlib_docs/tables.py`
Purpose: schema generator input for the stdlib docs tables. Important configuration: `StdlibDocsModulesTable` is SQL-exposed as `__intrinsic_stdlib_modules`, while tables/functions/macros use `sql_name="not_exposed_to_sql"` because the C++ static table functions provide the SQL surface. Dependencies are the trace-processor table generator APIs and generated `tables_py.h`. Integration role: fixes column order/types used by the C++ cursor writers, including JSON string columns like `args` and `cols`. Risks: schema and C++ row population must stay aligned; `ALL_TABLES` must remain sorted for generator conventions. Study note: booleans are stored as `CppInt64`/integer flags.
