# Research: sources/lttng-tools/src/bin/lttng/commands/destroy.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/destroy.cpp`
- Purpose: implements `lttng destroy`, including single-session, glob, or all-session deletion with optional waiting for pending data and destruction completion.
- Important symbols/configuration: `opt_no_wait`; `destroy_session(const lttng_session&)`; `destroy_sessions(const lttng::cli::session_spec&)`; option flags `--all`, `--glob`, `--no-wait`.
- Dependencies: newer C++ wrapper types (`lttng::ctl::session_list`, `lttng::cli::session_spec`), exception helpers, scope-exit, destruction-handle APIs, `lttng_stop_tracing_no_wait`, `lttng_data_pending`, archive-location printing, and MI serialization.
- Integration role: more modern command implementation that uses typed wrappers and exception-based ctl error handling instead of pure C-style branching. It also cleans default-session config when the destroyed session matches `.lttngrc`.
- Risks: mixed exception and return-code control flow increases cognitive load; there is a suspicious `SHOW_HELP()` branch assigning uninitialized `ret` to `command_ret`; command success is computed before leftover-argument validation and then corrected, so flow is easy to misread.
- Study notes: useful contrast with older files: RAII wrappers, typed session listing/filtering, and more explicit fatal-vs-warning-vs-error distinction.
