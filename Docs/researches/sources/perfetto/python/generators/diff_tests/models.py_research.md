# Research: sources/perfetto/python/generators/diff_tests/models.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/diff_tests/models.py`
Purpose: shared datamodels for diff-test discovery, configuration, execution results, and performance reporting.

Important symbols/configuration: `Config` centralizes runner inputs such as descriptor paths, extension descriptors, SQL overrides, and parallelism. `TestType` distinguishes query/metric/metric-v2/structured-query. `TestCase`, `PerfResult`, and `TestResult` wrap normalized test metadata and outcome parsing.

Dependencies/integration: imported by loader, runner, and executors. `TestCase.blueprint` ties back to the blueprint DSL in `testing.py`.

Risks/study notes: `PerfResult` and `TestResult` use assertions for file-format assumptions (`len(perf_lines)==1`, two comma-separated numbers), so malformed perf output aborts rather than degrading gracefully. Output normalization strips leading/trailing whitespace aggressively before comparison.
