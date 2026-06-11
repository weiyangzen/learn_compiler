# Research: sources/lttng-tools/src/bin/lttng/utils.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/utils.cpp`
- Collects shared CLI helpers: default-session lookup, option/command listing, count-order bit helpers, relayd spawning/checking, domain validation, session stats reporting, help display, archive-location printing, session selection, and kernel-tracer status reporting.
- Important symbols include `get_session_name*()`, `list_commands()`, `list_cmd_options*()`, `get_count_order_*()`, `spawn_relayd()`, `check_relayd()`, `print_session_stats()/get_session_stats_str()`, `show_cmd_help()`, `print_trace_archive_location()`, `lttng::cli::list_sessions()`, and `print_kernel_tracer_status_error()`. Dependencies span config helpers, liblttng control APIs, sockets, `fnmatch`, and shared exception wrappers.
- Integration role is very broad: many command files rely on this for default-session semantics and multi-session selection. Risks/study notes: session-stat collection walks sessions/domains/channels live against the daemon, and `list_sessions()` mixes exception-based and legacy return-code styles.
