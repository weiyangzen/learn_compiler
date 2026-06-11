# Research: sources/lttng-modules/include/instrumentation/events/lttng.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/lttng.h`
- Purpose: Defines the core `lttng_logger` event for user-space text pushed into the kernel tracer.
- Important symbols/configuration: Single event with `ctf_user_sequence_text(char, msg, text, size_t, len)`, meaning the payload is copied from a user pointer.
- Dependencies/integration: Minimal dependency surface; integrates the logger facility into the generic LTTng trace stream.
- Risks/study notes: Main concern is user-memory access semantics and payload size, not version compatibility.
