# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_shell_transitions.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_shell_transitions.py`
Purpose: parser/module tests for shell transition protos, handlers, participants, and weird args-table cases. Important symbols: `window_manager_shell_transitions`, statuses `played/aborted/merged`, handler table `window_manager_shell_transition_handlers`, module `android.winscope.transitions`, and participant metadata/rect joins. Dependencies/integration: consumes several textproto fixtures and exercises both top-level rows and arg expansion. Risks/study notes: this is a dense contract surface: missing/partial lifecycle states, merge semantics, raw-proto preservation, and participant rect normalization are all asserted.
