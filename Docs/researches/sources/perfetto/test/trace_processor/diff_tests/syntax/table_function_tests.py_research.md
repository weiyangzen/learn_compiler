# Research: sources/perfetto/test/trace_processor/diff_tests/syntax/table_function_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/syntax/table_function_tests.py`
Purpose: tests user-defined Perfetto table functions and legacy view-function creation. Important symbols are `RETURNS TABLE(...)`, legacy `create_view_function(...)`, replacement via `CREATE OR REPLACE`, and the partial-drop regression where a function depends on a table later dropped. Dependencies are the SQL engine and diff-test harness on empty traces. Integration role is to pin table-function creation syntax, invocation (`SELECT * FROM f(5)`), and some lifecycle behavior around dependent objects. Risks/study notes: `test_legacy_table_function_drop_partial` has empty expected output because success is “no crash/error,” making it a structural regression guard more than a result-value test.
