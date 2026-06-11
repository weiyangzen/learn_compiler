# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/hotplug.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/hotplug.sql`
Purpose: reconstructs per-CPU offline/online spans and suspend spans from hotplug and suspend traces. Important symbols: `_cpu_hotplug_offline` interprets `cpu_hotplug` slices by comparing hotplugged CPU with `action_cpu`; `_gapless_hotplug_slices` fills gaps and emits full-trace “always online” rows for CPUs without offline events; `_gapless_suspend_slices` converts Android suspend state to a boolean `suspended` flag. Dependencies/integration: uses `android.suspend`, `time.conversion`, device CPU inventory, and low-level `slice/track` tables. Risks/study notes: the 100 µs pocket-filter is heuristic cleanup; hotplug semantics depend on specific track argument names; the suspend table assumes `android_suspend_state` is already gapless and correctly normalized.
