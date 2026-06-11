# Research: sources/lttng-tools/src/bin/lttng-sessiond/dispatch.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/dispatch.hpp`
- Purpose: declares thread launch entry point for the UST registration dispatcher.
- Important symbols: `launch_ust_dispatch_thread(...)`.
- Dependencies: `lttng-sessiond.hpp` for `ust_cmd_queue` and related types.
- Integration role: minimal public surface for thread creation from sessiond startup code.
- Risks: header parameter name `apps_cmd_notify_write_fd` differs slightly from `.cpp`’s `apps_cmd_notify_pipe_write_fd`, but type/position match.
- Study notes: behavior is entirely in `dispatch.cpp`.
