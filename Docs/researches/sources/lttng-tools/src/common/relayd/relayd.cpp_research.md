# Research: sources/lttng-tools/src/common/relayd/relayd.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/relayd/relayd.cpp`
- Purpose: major relay daemon client transport implementation, covering protocol negotiation, session creation, stream creation, metadata/index/data control messages, rotation, trace chunk operations, and configuration queries across multiple relayd protocol versions.
- Important symbols: helper gates `relayd_supports_chunks()` / `relayd_supports_get_configuration()`, transport helpers `send_command()` and `recv_reply()`, versioned `relayd_create_session_*()` and `relayd_add_stream_*()` variants, and public operations such as `relayd_version_check()`, `relayd_add_stream()`, `relayd_rotate_streams()`, `relayd_create_trace_chunk()`, `relayd_get_configuration()`.
- Dependencies: relayd/sessiond communication structs, endian helpers, trace chunk/index utilities, string helpers, dynamic buffer, `LTTNG_OPTIONAL`, and the socket ops vtable on `lttcomm_relayd_sock`.
- Integration role: this is the compatibility layer between session/consumer-side code and remote relayd protocol revisions, with extensive version branching based on `major/minor`.
- Risks/study notes: many paths translate protocol-specific success/error replies to generic `0/-1`, so detailed relayd error codes are often logged but not propagated; all wire structs are endian-converted explicitly and therefore ABI-sensitive; `send_command()` retries `sendmsg()` after failure before capturing the final error, which complicates failure semantics and may mask the original errno.
