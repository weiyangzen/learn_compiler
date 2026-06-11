# Research: sources/perfetto/python/generators/diff_tests/test_executor.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/diff_tests/test_executor.py`
Purpose: execution backends for the four supported diff-test modes.

Important symbols/configuration: abstract `TestExecutor` wraps subprocess launch with `get_env(ROOT_DIR)`. `QueryTestExecutor`, `MetricTestExecutor`, `MetricV2TestExecutor`, and `StructuredQueryTestExecutor` construct trace processor command lines, parse stdout/stderr, and materialize `TestResult`. `_output_to_text_proto()` dynamically decodes hex-encoded binary proto output using descriptor files, including the vendored pprof descriptor.

Dependencies/integration: depends on protobuf text parsing, `ProtoManager`, blueprint types from `testing.py`, and the external `trace_processor` CLI semantics (`--run-metrics`, `query`, `--summary-spec`, etc.).

Risks/study notes: several broad `except:` blocks intentionally collapse decode/post-processing errors into placeholder strings, which helps test continuation but can hide root causes. Command assembly assumes specific CLI flags and output formats from `trace_processor`. Temporary spec/perf files are manually removed, so interrupted runs can leak files.
