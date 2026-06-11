# Research: sources/perfetto/test/trace_processor/diff_tests/syntax/include_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/syntax/include_tests.py`
Purpose: tests stdlib/module import syntax. Important symbols are legacy `IMPORT('time.conversion')` and modern `INCLUDE PERFETTO MODULE time.conversion`, including the case where both are used in one query. Dependencies are an empty trace and the module loader/parser. Integration role is minimal but important syntax coverage for backward compatibility and modern include semantics. Risks/study notes: tests only assert successful inclusion, not whether functions from the module behave correctly beyond a single `time_to_ns(1)` call.
