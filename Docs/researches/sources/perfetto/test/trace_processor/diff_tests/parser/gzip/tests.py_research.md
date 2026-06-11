# Research: sources/perfetto/test/trace_processor/diff_tests/parser/gzip/tests.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/gzip/tests.py`
Single regression test for gzip multi-stream input handling. `Gzip(TestSuite)` loads `sfgate-gzip-multi-stream.json.gz` via `DataPath` and validates that the parser can read slices from a concatenated gzip stream. Dependencies are only the diff-test harness and the generic `slice` table. Integration role is parser-format coverage rather than domain logic. Risk: because it only checks first 10 slices, decompression bugs that preserve early data but truncate later streams could slip through.
