# Research: sources/perfetto/tools/diff_test_trace_processor.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/diff_test_trace_processor.py`
Purpose: CLI entrypoint for running trace processor diff tests. Important symbols are argument parsing for descriptors, optional extension descriptors, `Config`, `DiffTestsRunner`, venv/protobuf availability guard, slowest-test reporting, and perf-metrics JSON emission. Dependencies are diff-test framework modules and generated descriptor files expected adjacent to the trace processor build output. Integration role: main developer/test harness launcher for SQL diff tests, bridging built binaries, descriptors, test filtering, and performance reporting. Risks: default descriptor path derivation assumes a specific build-output layout; failure messaging is good for missing protobuf but other path errors surface later.
