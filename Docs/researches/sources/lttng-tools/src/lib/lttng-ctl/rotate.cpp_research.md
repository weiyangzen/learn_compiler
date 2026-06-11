# Research: sources/lttng-tools/src/lib/lttng-ctl/rotate.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/rotate.cpp`
- Purpose: session rotation control/query API, including immediate rotate requests, polling rotation state, archive-location retrieval, and schedule management.
- Key symbols: `ask_rotation_info()` requests `ROTATION_GET_INFO`; `lttng_rotation_handle_get_state()` caches archive location on completed rotations; `lttng_rotate_session()` allocates a handle from returned `rotation_id`; `lttng_rotation_update_schedule()` adds/removes size-threshold or periodic schedules; schedule create/get/set/destroy helpers model two concrete schedule types.
- Dependencies/integration: built on `lttng_ctl_ask_sessiond()`, `lttcomm_session_msg`, `lttng_trace_archive_location_*`, rotation-specific internal structs, and `container_of`.
- Risks/study notes: schedule API pretends to support arbitrary multiple schedules, but implementation comments admit sessiond currently supports one per type; archive location is cached because sessiond may later expire it.
