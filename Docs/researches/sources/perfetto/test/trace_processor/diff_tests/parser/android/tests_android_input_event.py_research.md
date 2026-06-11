# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_android_input_event.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_android_input_event.py`
Purpose: parser/module tests for Android input event tables, dispatch tables, and args expansion. Important symbols: module `android.input`, tables `android_key_events`, `android_motion_events`, `android_input_event_dispatch`, intrinsic raw-proto tables, and rich arg keys like `pointer[0].axis_value[...]`. Dependencies/integration: consumes `input_event_trace.textproto` and exercises normalized tables plus args fanout. Risks/study notes: schema is detailed and highly structured; this file is the clearest visible contract for how input protos become relational rows and arg names.
