# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests.py`
Purpose: broad Android parser suite covering system-property import, binder transaction parsing, user-list dedup, and machine-id handling. Important symbols: `android_system_property`, tables `counter_track`, `slice`, module `android.user_list`, systrace binder events, and `machine_id`-scoped tracks. Dependencies/integration: uses `TextProto`, `Systrace`, SQL modules, and raw parser tables rather than higher-level metrics. Risks/study notes: valuable for parser contracts: counter/slice names (`ScreenState`, `DeviceStateChanged`), binder duration materialization, and dedup semantics for repeated user-list data.
