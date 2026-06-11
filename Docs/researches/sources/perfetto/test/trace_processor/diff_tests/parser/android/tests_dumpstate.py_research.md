# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_dumpstate.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_dumpstate.py`
Purpose: parser tests for standalone dumpstate/raw-text and battery-stats checkin ingestion. Important symbols: `RawText`, table `android_dumpstate`, `ScreenState` counter of type `screen_state`, and `WakeLocks` track derived from checkin history lines. Dependencies/integration: exercises non-proto text parsing paths. Risks/study notes: line-preserving behavior is asserted for trivial dumpstate input; checkin parsing converts compact history syntax into both counters and slices.
