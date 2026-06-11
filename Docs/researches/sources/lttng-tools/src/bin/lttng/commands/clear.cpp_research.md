# Research: sources/lttng-tools/src/bin/lttng/commands/clear.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/clear.cpp`
- Purpose: implements `lttng clear`, clearing one session or all sessions through asynchronous clear handles.
- Important symbols/configuration: global `opt_clear_all`; `long_options[]` uses `popt`; `clear_session()` polls `lttng_clear_handle_wait_for_completion()` and then fetches the final `lttng_error_code`.
- Dependencies: `lttng_clear_session`, `lttng_clear_handle_*`, `lttng_list_sessions`, session-name lookup via `get_session_name()`, and MI helpers for structured output.
- Integration role: thin CLI wrapper over session clearing. It resolves target sessions, emits wait/progress messages, and writes cleared-session summaries in MI mode.
- Risks: `clear_all_sessions()` logs `lttng_strerror(ret)` when `count < 0`, but `ret` still holds `CMD_SUCCESS`, not the listing error; global `writer`/option state means command code is not reentrant; wait loop prints progress directly to stdout, which couples UX and control flow.
- Study notes: good file to trace the older command style used throughout this directory: `popt` parsing, optional default-session fallback, MI open/close scaffolding, then direct ctl API calls.
