# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/kernel_wakelocks.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/kernel_wakelocks.sql`
Purpose: converts wakelock counters into held-duration intervals adjusted for suspend time. Key symbols: `_kernel_wakelock_track`, `_android_kernel_wakelocks_base`, `_android_kernel_wakelocks_joined`, `android_kernel_wakelocks`; dependencies are `counters.intervals` and `android.suspend`. Integration role: joins wakelock counters to suspend/awake spans so downstream queries can reason about awake-time holding ratio instead of raw elapsed time. Risks/study: `held_dur` comes from counter deltas (`next_value - value`), so counter semantics must match expectations; `held_ratio` clamps invalid divisions but cannot fix bad source counters.
