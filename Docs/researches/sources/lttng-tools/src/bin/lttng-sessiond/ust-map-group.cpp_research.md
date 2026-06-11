# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-map-group.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-map-group.cpp`
- Purpose: implements UST map-group creation and local operations over UST counters backing map channels.
- Important symbols/configuration: `bitness_from_value_type()` maps config value types to `lttng_ust_ctl_counter_bitness`; `to_tracer_coalesce_hits()` maps update policy; `map_group::create_from_config()` allocates per-CPU shm fds, creates a local counter, builds app-visible counter handles, then per-CPU handles.
- Dependencies/integration: depends on `map_channel_configuration`, `ust_object_data`, shared-memory helpers, and `lttng_ust_ctl_*counter*` APIs; returned `map_group` stores both sessiond-local and app-facing counter representations.
- Risks: fd ownership transfer is subtle and guarded with `scope_exit`; counter index out-of-range is translated from `-EOVERFLOW`; unsupported enum cases `abort()`, so config invariants must hold before entry.
- Study notes: `aggregate_element()` and `clear_element()` are local mmap-backed operations, not app RPCs; the design intentionally splits local counter state from app-side object handles.
