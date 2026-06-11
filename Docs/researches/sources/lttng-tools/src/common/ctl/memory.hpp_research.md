# Research: sources/lttng-tools/src/common/ctl/memory.hpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/ctl/memory.hpp`
- Purpose: RAII wrappers for liblttng-owned heap objects and thin container adapters for C arrays returned by control APIs.
- Important symbols: `event_rule_uptr`, `handle_uptr`, `notification_uptr`, `lttng_channel_uptr`, array wrappers `lttng_session_uptr`/`lttng_channels_uptr`; `details::c_array_storage`, `c_array_storage_operations`, `element_list`; public `session_list` and `channel_list`.
- Dependencies/integration/risks: relies on `create_deleter_class` and `random_access_container_wrapper`; comments document the important ABI distinction between freeing single `lttng_channel` via destroy function vs flat arrays via `free`; move-only storage and `shrink()` imply callers must preserve count correctness.
