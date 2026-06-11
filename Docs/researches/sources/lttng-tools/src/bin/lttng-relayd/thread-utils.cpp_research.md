# Research: sources/lttng-tools/src/bin/lttng-relayd/thread-utils.cpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/thread-utils.cpp`
- Purpose: provides shared thread shutdown plumbing around a global quit pipe and poll-set creation.
- Important symbols/config:
  - `thread_quit_pipe[2]`.
  - APIs: `relayd_init_thread_quit_pipe()`, `relayd_notify_thread_quit_pipe()`, `relayd_close_thread_quit_pipe()`, `relayd_is_thread_quit_pipe()`, `create_named_thread_poll_set()`.
- Dependencies:
  - fd tracker pipe/poll helpers, `lttng_write`, relay globals.
- Integration role:
  - Listener and worker poll sets always include the quit pipe, giving a common cancellation mechanism.
  - `lttng_relay_stop_threads()` in `main.cpp` relies on this for coordinated shutdown.
- Risks:
  - Single global quit pipe means failure or accidental reuse affects all threads.
- Study notes:
  - Small but central utility; understanding it makes the thread loops easier to follow.
