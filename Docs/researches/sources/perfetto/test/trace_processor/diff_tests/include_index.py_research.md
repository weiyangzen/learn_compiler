# Research: sources/perfetto/test/trace_processor/diff_tests/include_index.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/include_index.py`
- Purpose: central registry that imports and enumerates all diff-test suites, then materializes them into `DiffTestBlueprint` instances.
- Important symbols: `fetch_all_diff_tests`, large categorized lists (`parser_tests`, `metrics_tests`, `stdlib_tests`, `syntax_tests`, `tables_tests`, `summary_tests`), plus special Chrome stdlib handling via `CHROME_STDLIB_TESTSUITES`.
- Dependencies/integration: depends on `python.generators.diff_tests.testing` and a very large set of test-suite modules under `diff_tests.*`; manipulates `sys.path` to allow package-style imports without name conflicts.
- Risks/study notes: this file is the manifest/index for trace-processor diff tests; import cost and accidental breakage surface here quickly. Ordering is explicit and affects aggregate test enumeration.
