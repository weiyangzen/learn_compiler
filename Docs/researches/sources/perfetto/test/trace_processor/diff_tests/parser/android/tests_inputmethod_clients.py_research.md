# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_inputmethod_clients.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_inputmethod_clients.py`
Purpose: parser/module tests for Winscope InputMethod client snapshots. Important symbols: module `android.winscope.inputmethod`, table `android_inputmethod_clients`, rich nested arg keys under `client.*`, and intrinsic raw-proto table `__intrinsic_inputmethod_clients`. Dependencies/integration: consumes `inputmethod_clients.textproto`. Risks/study notes: table rows are snapshot-like, timestamped states; deep arg-key naming stability matters for downstream SQL.
