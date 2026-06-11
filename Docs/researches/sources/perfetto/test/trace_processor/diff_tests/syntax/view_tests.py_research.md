# Research: sources/perfetto/test/trace_processor/diff_tests/syntax/view_tests.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/syntax/view_tests.py`
Purpose: minimal regression coverage for `CREATE PERFETTO VIEW` and `CREATE OR REPLACE PERFETTO VIEW`. Important symbol is `PerfettoView(TestSuite)` with two blueprints proving creation and replacement, including case-insensitive lookup (`Foo` then `foo`). Dependencies are the same diff-test harness types as table tests. Integration role: confirms view syntax remains supported alongside newer table syntax. Risk is low coverage: it does not test view metadata, dependencies, or failure modes.
