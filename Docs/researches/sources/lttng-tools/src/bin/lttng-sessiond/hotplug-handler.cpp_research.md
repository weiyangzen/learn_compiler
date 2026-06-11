# Research: sources/lttng-tools/src/bin/lttng-sessiond/hotplug-handler.cpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/hotplug-handler.cpp`
- Purpose: implements a thread that watches kernel stream-group file descriptors for hotplug-related readability and dispatches work back to the owning session’s kernel orchestrator.
- Important symbols: `tracked_stream_group` stores `stream_group*` plus `session_id`; `process_commands()` consumes `ADD_STREAM_GROUP`, `REMOVE_STREAM_GROUP`, and `QUIT` from a `command_queue`; the poller callback looks up the session and calls `session->get_kernel_orchestrator().handle_stream_group_hotplug(...)`.
- Dependencies/configuration: depends on `lttng::poller`, session list locking, `modules::stream_group::tracer_handle()`, health registration under `HEALTH_SESSIOND_TYPE_KERNEL`, and the command type declared in `hotplug-handler.hpp`.
- Integration role: launched from `main.cpp` only when kernel tracing is active; it is the asynchronous bridge between kernel stream-group readiness and per-session kernel orchestration.
- Risks/study notes: session-not-found during hotplug is treated as fatal and aborts; tracked stream groups are keyed solely by FD, so correctness assumes FD uniqueness and prompt `REMOVE_STREAM_GROUP` cleanup by the orchestrator destructor path.
