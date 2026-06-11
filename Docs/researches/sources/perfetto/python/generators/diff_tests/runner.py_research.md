# Research: sources/perfetto/python/generators/diff_tests/runner.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/diff_tests/runner.py`
Purpose: top-level diff test runner that discovers tests, determines enabled modules, generates traces, dispatches executors, and formats aggregate output.

Important symbols/configuration: `DiffTestsRunner.run()` builds metric descriptor defaults, uses `ProcessPoolExecutor`, and collects `TestResults`. `_run_test()` chooses `QueryTestExecutor`, `MetricTestExecutor`, `MetricV2TestExecutor`, or `StructuredQueryTestExecutor`. `_get_build_config()` probes `__intrinsic_modules` from the trace processor binary.

Dependencies/integration: coordinates `TestLoader`, `trace_generator.generate_trace_file`, executor classes, and `ProtoManager`. It is the control plane for the Python diff-test framework.

Risks/study notes: worker execution is process-based, so all objects passed into pool jobs must remain pickle-safe. `_get_build_config()` shells out to the target binary, making discovery sensitive to binary availability and runtime environment. Failure formatting mutates `result.passed = False` on mismatch/nonzero exit, even if the original result was otherwise marked differently.
