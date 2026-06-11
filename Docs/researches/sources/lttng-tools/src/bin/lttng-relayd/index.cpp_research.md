# Research: sources/lttng-tools/src/bin/lttng-relayd/index.cpp

Source group: `group-007314-291b65429b16`
Grouped report: `Docs/researches/groups/group-007314-291b65429b16_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/index.cpp`
- Purpose: manages per-packet `relay_index` objects keyed by network sequence number, including creation, deduplicated insertion, data/file attachment, flushing to disk, closure, and tracefile-rotation adjustments.
- Important symbols: `relay_index_create()`, `relay_index_add_unique()`, `relay_index_get_by_id_or_create()`, `relay_index_set_file()`, `relay_index_set_data()`, `relay_index_try_flush()`, `relay_index_switch_all_files()`, and `relay_index_set_control_data()` which converts control-plane index data to on-disk big-endian `ctf_packet_index`.
- Dependencies/integration: bound to `relay_stream` lifetime and `indexes_ht`; uses RCU/refcounting, per-index mutexes, `lttng_index_file_*` I/O, and stream counters like `indexes_in_flight` and `pos_after_last_complete_data_index`.
- Risks/study notes: lock hierarchy is stream lock -> index lock, with RCU reads around refcount ops; `relay_index_try_flush()` only flushes once both file and data are present; `relay_index_switch_file()` logs `"No index_file"` but returns success, so callers cannot distinguish that case from a real switch.
