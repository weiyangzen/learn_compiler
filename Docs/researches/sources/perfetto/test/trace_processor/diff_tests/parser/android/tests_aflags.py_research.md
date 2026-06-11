# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_aflags.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_aflags.py`
Purpose: parser coverage for `android_aflags` packets and error logging. Important symbols: module table `android_aflags`, enum-like textual outputs (`read-write`, `local`, `aconfigd`, `boolean`), and `_trace_import_logs` row `android_aflags_errors`. Dependencies/integration: pure `TextProto` parser test. Risks/study notes: human-readable enum rendering is part of the asserted contract, not just raw numeric values.
