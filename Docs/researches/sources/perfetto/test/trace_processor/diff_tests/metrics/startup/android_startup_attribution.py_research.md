# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_attribution.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_attribution.py`
Purpose: synthetic startup trace focused on attribution of dex, verify-class, class-init, JIT, GC, and binder costs. Important symbols: long-lived startup window `LAUNCH_START_TS`..`LAUNCH_END_TS`, named threads (`Jit thread pool`, `HeapTaskDaemon`, `Binder`, `fonts`), `OpenDexFilesFromOat`, `VerifyClass`, `L...;` class-init slices, and binder transactions. Dependencies/integration: consumed by `android_startup` attribution logic. Risks/study notes: it distinguishes by both slice name and thread role; many near-miss cases are included intentionally (matching name on wrong thread, matching thread with wrong name, slices outside startup).
