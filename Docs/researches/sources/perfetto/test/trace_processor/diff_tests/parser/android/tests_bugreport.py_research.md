# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_bugreport.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_bugreport.py`
Purpose: tests Android bugreport ZIP parsing into battery-stats history, logcat, dumpstate, intrinsic file ordering, and dumpsys-derived modules. Important symbols: tables `android_logs`, `android_dumpstate`, `__intrinsic_trace_file`, module `android.dumpsys.show_map`, and trace asset `bugreport-crosshatch-SPB5.zip`. Dependencies/integration: parser-level tests over a multi-file container trace. Risks/study notes: there are two methods named `test_android_bugreport_trace_types`; in Python the latter definition overrides the former within the class, so only the second survives unless the harness inspects functions before class creation.
