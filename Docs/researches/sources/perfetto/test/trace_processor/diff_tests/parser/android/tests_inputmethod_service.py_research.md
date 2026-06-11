# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_inputmethod_service.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_inputmethod_service.py`
Purpose: parser/module tests for InputMethodService snapshots. Important symbols: `android_inputmethod_service`, nested args for `configuration`, `input_binding`, `last_computed_insets.*`, `soft_input_window.window_state`, and `where`. Dependencies/integration: same Winscope inputmethod module, backed by `inputmethod_service.textproto`. Risks/study notes: configuration strings are large opaque payloads; tests mostly ensure capture and surfacing rather than semantic parsing.
