# Research: sources/lttng-tools/src/bin/lttng-sessiond/clear.cpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/clear.cpp`
- Purpose: implements session clearing, including optional deferred client reply when trace output deletion completes through rotation.
- Important symbols: `cmd_clear_session()` stops active kernel/UST orchestrators, clears buffers, uses rotation with `LTTNG_TRACE_CHUNK_COMMAND_TYPE_DELETE` to delete stream files when `output_traces` is set, restarts tracing if needed, and opens packets afterward for viewer-visible boundaries; `cmd_clear_session_reply()` sends deferred success reply and closes the client socket.
- Dependencies: command/session/orchestrator APIs, defaults/error/utils, Unix socket send/close helpers.
- Integration role: clear is a high-level lifecycle command spanning tracer stop/clear/start plus consumer/relay cleanup behavior.
- Risks: relay support is version-gated and separately guarded by `relay_allows_clear`; asynchronous reply ownership is delicate because `sock_fd` may be transferred to notifier machinery; repeated clears after stop/clear or stop/rotation are intentionally no-ops.
- Study notes: the important design detail is that local/remote trace file deletion is delegated to the rotation subsystem, not done inline by clear itself.
