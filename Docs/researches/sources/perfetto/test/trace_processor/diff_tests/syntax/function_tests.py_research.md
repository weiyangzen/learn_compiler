# Research: sources/perfetto/test/trace_processor/diff_tests/syntax/function_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/syntax/function_tests.py`
Purpose: tests user-defined Perfetto scalar functions, legacy creation APIs, recursion, memoization, and delegation. Important symbols are `CREATE PERFETTO FUNCTION ... RETURNS ... AS ...`, legacy `create_function(...)`, `EXPERIMENTAL_MEMOIZE`, recursive examples (`factorial`, string recursion, subtree size), and variadic `DELEGATES TO hash`. Dependencies are only the SQL engine and diff-test harness over empty traces or inline tables. Integration role is semantic coverage for the function system, including replacement, duplicate creation, return typing, memoization of non-NULL results, and variadic forwarding. Risks/study notes: recursive tests double as performance checks because they become infeasible without memoization; return-type handling for `FLOAT` and `STRING` is explicitly covered.
