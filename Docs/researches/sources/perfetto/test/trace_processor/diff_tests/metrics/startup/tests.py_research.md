# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests.py`
Purpose: small startup suite for installd/dex2oat overlap, unlock overlap, and a real warm-start trace. Important symbols: `Metric('android_startup')`, traces `android_startup_installd_dex2oat*.py`, `android_startup_unlock.py`, and `api31_startup_warm.perfetto-trace`. Dependencies/integration: mostly golden-file-backed harness entries. Risks/study notes: this file is a narrow smoke/regression entry, not full startup coverage.
