# Research: sources/lttng-tools/include/lttng/session-descriptor.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/session-descriptor.h`
Public API for constructing recording-session descriptors across regular, snapshot, and live modes with local/network/no-output variants. Important symbols are the opaque descriptor, `lttng_trace_format`, multiple constructor families, `get_session_name`, `set_trace_format`, and destroy. It is the modern typed replacement for older `lttng_create_session*` functions, encapsulating URL validation and mode-specific defaults. Main study note: comments carefully define default output-path generation and valid control/data URL combinations, which are critical for correct use.
