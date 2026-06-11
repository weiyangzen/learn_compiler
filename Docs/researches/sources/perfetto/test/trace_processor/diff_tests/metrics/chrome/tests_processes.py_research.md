# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/tests_processes.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/tests_processes.py`
Purpose: diff-test suite for Chrome process/thread extraction and missing-process heuristics. Important symbols: `ChromeProcesses(TestSuite)` with tests around `RUN_METRIC('chrome/chrome_processes.sql')`, `chrome_process`, `chrome_thread`, and `experimental_missing_chrome_processes`; it also checks args keys like `chrome.process_type` and active-processes arg expansion. Dependencies/integration: uses `DiffTestBlueprint`, `DataPath`, `TextProto`, `Csv`, `Path` from the diff-test harness and validates metric output against both real traces and tiny synthetic protos. Risks/study notes: coverage is schema-sensitive and order-sensitive; notable edge cases are swapper `tid_override: 0`, empty `chrome_process {}` descriptors, and both legacy and extension forms of active-process fields.
