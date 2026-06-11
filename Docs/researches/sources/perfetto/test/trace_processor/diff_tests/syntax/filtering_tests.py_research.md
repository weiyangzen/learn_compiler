# Research: sources/perfetto/test/trace_processor/diff_tests/syntax/filtering_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/syntax/filtering_tests.py`
Purpose: parser/runtime conformance tests for Perfetto SQL comparison and `IN` semantics across types. Important symbols are many tiny `CREATE PERFETTO TABLE` fixtures, checks comparing `=` against `IN (...)`, null handling, ordering of NULL vs empty string, `LIKE ... LIMIT`, large `IN` lists, and precision-boundary cases near `2^53`. Dependencies are both inline tables and `example_android_trace_30s.pb` for real `slice` data. Integration role is low-level semantic protection for the query engine’s SQLite-compatibility layer, especially hash-lookup `IN` paths and cross-type comparisons. Risks/study notes: comments explicitly frame these as matching SQLite datatype rules; the repeated equality-vs-`IN` comparisons are especially valuable for catching divergent optimizer paths.
