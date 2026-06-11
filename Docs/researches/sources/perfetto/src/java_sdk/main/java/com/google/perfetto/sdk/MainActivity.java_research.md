# Research: sources/perfetto/src/java_sdk/main/java/com/google/perfetto/sdk/MainActivity.java

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/java/com/google/perfetto/sdk/MainActivity.java`
Purpose: sample Android activity invoking the JNI-backed Perfetto trace capture and surfacing a basic result message. It acts as the app’s runtime smoke test.

Important symbols: `onCreate`, `PerfettoExampleWrapper.doRunPerfettoMain`, output file `from_java_example.pftrace`, and UI text update via `R.id.sample_text`. Dependencies: Android `Activity`, `Formatter`, `Log`, `TextView`, Java `File`. Integration role: exercises app->Java wrapper->JNI->native tracing end to end. Risks/study notes: work runs on the UI thread, including native trace creation and file I/O, which is acceptable for a sample but poor for production UX.
