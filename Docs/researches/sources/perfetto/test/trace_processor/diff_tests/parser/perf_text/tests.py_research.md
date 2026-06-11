# Research: sources/perfetto/test/trace_processor/diff_tests/parser/perf_text/tests.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/perf_text/tests.py`
Perf text-format parser smoke tests. Two cases load generic perf-as-text and simpleperf-as-text traces, include `stacks.cpu_profiling`, and inspect the first rows of `cpu_profiling_summary_tree` for symbol/mapping/count correctness. Integration role is format-import coverage for textual profiling exports into the shared stack-profile model. Risk: only summary-tree top rows are checked, so deeper calltree or sample-count issues may go undetected.
