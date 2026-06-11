# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-map-group.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-map-group.hpp`
- Purpose: declares the UST-specific `map_group` runtime wrapper around `sessiond::map::group<ust_object_data>`.
- Important symbols: `local_counter_uptr` RAII-manages `lttng_ust_ctl_daemon_counter`; methods expose config, app counter handle duplication, per-CPU handle duplication, aggregate, and clear operations.
- Dependencies/integration: references `config::map_channel_configuration`; uses `ust_object_data` for wire-format object handles sent to applications.
- Risks/study notes: comments document an important dual-reference model: `_local_counter` owns local shared-memory mappings while `_app_counter_handle` and base `maps()` entries are transport objects for app installation and attachment.
