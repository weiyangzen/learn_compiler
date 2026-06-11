# Research: sources/lttng-tools/src/bin/lttng-consumerd/lttng-consumerd.cpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-consumerd/lttng-consumerd.cpp`
Purpose: main program for the trace consumer daemon. Important symbols: global option vars, `opt_type`, `the_consumer_context`, `lttng_consumer_get_type()`, `sighandler()`, `set_signal_handler()`, `parse_args()`, `set_ulimit()`, tracepoint loader helpers, `create_pid_file()`, and `main()`. Depends on common consumer APIs, run-as worker setup, RCU, pthreads, Unix sockets, default path macros, optional UST tracepoint instrumentation, and health thread synchronization via `lttng_consumer_ready`. Integration role: parses mode (`kernel` vs `UST`), daemonizes, creates PID/error/command paths, initializes consumer context, spawns health/channel/metadata/data/sessiond threads, and tears everything down in ordered joins/barriers. Risks/study notes: signal handler touches shared state, daemon mode closes all FDs after `daemon()`, readiness spins on `usleep`, and multiple cleanup labels make control-flow correctness important.
