# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/dataframe_module.cc

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/dataframe_module.cc`
- Purpose: implements a SQLite virtual table module over Perfetto’s `dataframe::Dataframe`, including schema declaration, query planning, cursor execution, and row materialization.
- Important symbols: `SqliteOpToDataframeOp`, `CreateTableStmt`, `DataframeModule::Create/Connect/BestIndex/Filter/Column/Rowid`; `QueryPlan` serialization through `idxStr`; `SqliteValueFetcher` and `SqliteResultCallback`.
- Dependencies/integration: sits between SQLite vtab APIs and Perfetto dataframe core; uses planner concepts like filter/distinct/sort/limit specs and module state management.
- Risks/study notes: requires an `id` or `_auto_id` column; supports a fixed storage-type mapping and explicit constraint translation; constant `LIMIT/OFFSET` optimization is skipped if any unknown constraint is present.
