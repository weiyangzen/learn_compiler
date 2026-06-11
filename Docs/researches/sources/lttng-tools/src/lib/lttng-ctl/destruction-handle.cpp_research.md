# Research: sources/lttng-tools/src/lib/lttng-ctl/destruction-handle.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/destruction-handle.cpp`
- Purpose: async session-destruction completion handle, including final error code, rotation state, and optional archive location payload.
- Key symbols: `lttng_destruction_handle` keeps optional `destruction_return_code`, `rotation_state`, `location`, and receive-state machinery; `handle_state_transition()` parses `lttcomm_lttng_msg`, then `lttcomm_session_destroy_command_header`, then optional serialized archive location; `lttng_destroy_session_ext()` sends `DESTROY_SESSION` and hands socket ownership to the handle.
- Dependencies/integration: built on the same poll/buffer/socket pattern as `clear.cpp`, plus `lttng_trace_archive_location_create_from_buffer()` and rotation enums.
- Risks/study notes: protocol guards are stronger than `clear.cpp` via `DEFAULT_MAX_TRACE_ARCHIVE_LOCATION_PAYLOAD_SIZE`; only `COMPLETED`, `ERROR`, and `NO_ROTATION` rotation states are accepted, so new wire enum values would break old clients.
