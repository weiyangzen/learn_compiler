# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/tests.py`
Purpose: single smoke test that the entire stdlib can be included on an empty trace. Important symbols are `INCLUDE PERFETTO MODULE *;` and a trivial `SELECT 1`. Dependencies are only the parser/import machinery and an empty `TextProto`. Integration role is a coarse well-formedness gate across all stdlib modules. Risks/study notes: it catches syntax/import breakage, not semantic regressions.
