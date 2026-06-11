# Research: sources/lttng-tools/src/bin/lttng-relayd/lttng-viewer-abi.hpp

Source group: `group-007314-291b65429b16`
Grouped report: `Docs/researches/groups/group-007314-291b65429b16_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/lttng-viewer-abi.hpp`
- Purpose: defines the wire ABI for live-viewer commands, replies, enums, fixed limits, and packed protocol structs.
- Important symbols/configuration: enums for commands, attach/index/packet/metadata/new-stream/session return codes, `lttng_live_trace_format`, flags `LTTNG_VIEWER_FLAG_NEW_METADATA/NEW_STREAM`, and the versioned session-list payloads `lttng_viewer_session_2_4` and `lttng_viewer_session_2_15`.
- Dependencies/integration: relies on fixed-width integer types and `LTTNG_PACKED`; consumed directly by `live.cpp` for negotiation, serialization, and endianness conversion.
- Risks/study notes: endianness is a caller responsibility, not encoded in the types; protocol `2.15` uses variable-length non-NUL-terminated strings, so parsers must trust the embedded lengths; the comment on `lttng_viewer_cmd::cmd` mentions `lttcomm_relayd_command`, which looks like documentation drift relative to the viewer-specific enum used by the code.
