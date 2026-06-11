# Research: sources/perfetto/ui/src/plugins/org.chromium.OpenTableCommands/column_unittest.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.OpenTableCommands/column_unittest.ts`
- Purpose: unit-tests `argTableColumn(...).column` ID generation through `sqlColumnId`, covering plain arg-set columns and arg-set columns with an explicit source/join.
- Important symbols: `sqlColumnId`, `argTableColumn`; expected encodings are `arg_set_id[arg1]` and `foo[x=y].arg_set_id[arg1]`.
- Integration role: locks down stable column identity formatting for SQL-table UI code, which matters for column reuse/persistence.
- Risk/study note: coverage is narrow; only one join shape (`x=y`) and one alias are exercised.
