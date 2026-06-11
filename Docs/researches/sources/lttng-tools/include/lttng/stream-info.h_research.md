# Research: sources/lttng-tools/include/lttng/stream-info.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/stream-info.h`
Public API for retrieving runtime data-stream memory/ownership metadata for user-space channels. It defines opaque stream-info/set/set-of-sets objects, app bitness and status enums, getters for CPU binding and memory usage, ownership metadata (UID/PID), and top-level `lttng_channel_get_data_stream_info_sets()`. Integration role is observability and tooling around channel buffer state, likely complementing reclaim support. Risks are domain limitations and “information may vary depending on tracer support,” so callers must tolerate partial availability.
