# Research: sources/perfetto/src/trace_processor/plugins/string_functions/sqlite3_str_split_unittest.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/string_functions/sqlite3_str_split_unittest.cc`
Purpose: integration-style unit tests that register `StrSplit` in a real `PerfettoSqlConnection` and execute SQL. Important symbols: fixture `Sqlite3StrSplitTest`, helper `SplitStmt`, and cases covering no delimiter, single/multi-char delimiters, consecutive delimiters, and empty input. Dependencies include connection initialization, `SqlSource`, and SQLite stmt inspection. Integration role: validates end-to-end SQL registration and result extraction. Risks: helper constructs SQL by string concatenation without escaping, acceptable for fixed tests but not reusable. Study note: error cases (bad delimiter type, negative field) are not tested.
