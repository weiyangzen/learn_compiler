# Research: sources/lttng-tools/src/bin/lttng-sessiond/lttng-sessiond.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/lttng-sessiond.hpp`
- Purpose: central declarations for global sessiond process state, thread-shared queues, and a few helper structs used across the daemon.
- Important symbols: consumer states; globals like `the_sessiond_uuid`, tracer versions, notification/rotation handles, config, consumer data, command queues, trace class index, and page size; `command_ctx`, `ust_command`, `ust_cmd_queue`, `ust_reg_wait_queue`, `ust_reg_wait_node`.
- Dependencies/configuration: includes notification/rotation/session/config/UST headers plus URCU queue types.
- Integration role: hub header tying together `main.cpp`, globals, worker threads, and cross-thread command/deferred-cleanup mechanisms.
- Risks/study notes: comments highlight concurrency hazards, especially the deferred UST app unregistration queue used to avoid deadlocks with notification processing and session locks.
