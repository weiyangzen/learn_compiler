# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/window_functions_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/window_functions_tests.py`
Purpose: diff-test coverage for built-in/window-style stdlib functions, mainly `LAST_NON_NULL(...) OVER (...)` and `INTERNAL_LAYOUT(ts, dur) OVER (...)`. Important symbols are `PreludeWindowFunctions(TestSuite)` and per-case `DiffTestBlueprint`s using tiny inline tables over empty `TextProto` traces. Dependencies are the diff-test harness plus SQL engine support for window frames, partitions, and the two functions under test. Integration role is regression protection for null propagation, forward-looking frames, partition isolation, instant events (`dur = 0`), open-ended events (`dur = -1`), and layout depth assignment. Risks/study notes: method names say “first” while SQL uses `LAST_NON_NULL`, so behavior should be read from expected outputs, not test names; coverage is narrow to ascending order and small synthetic datasets.
