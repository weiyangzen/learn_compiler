# Research: sources/lttng-tools/src/bin/lttng-sessiond/notification-thread.cpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/notification-thread.cpp`

Purpose: implementation of the notification thread event loop, socket setup, poll-set initialization, and state lifecycle.

Important symbols/configuration:
- `notifier_consumption_paused`: exported test hook.
- `notification_thread_handle_create/destroy()`: owns command queue eventfd and consumer-monitor pipe read fds.
- `notification_channel_socket_create/destroy()`: builds/unlinks the sessiond notification UNIX socket using `DEFAULT_NOTIFICATION_CHANNEL_UNIX_SOCK`.
- `init_thread_state()/fini_thread_state()`: allocate/destroy all lock-free hash tables and the action executor.
- `thread_notification()`: main poll loop dispatching:
  - new client connections,
  - internal commands,
  - consumer channel monitoring samples,
  - tracer event notifier pipes,
  - client socket I/O.
- `state.restart_poll`: forces a fresh `poll_wait()` after handlers mutate the watched fd set.

Dependencies:
- Command/event handlers are delegated to sibling units such as `notification-thread-commands.hpp` and `notification-thread-events.hpp`.
- Health subsystem, RCU registration, `lttng_poll`, action executor.
- Socket permissions depend on `the_config.tracing_group_name`.

Integration role:
- Central runtime for trigger registration, client subscriptions, channel/session state tracking, and tracer event delivery.
- Exposes `launch_notification_thread()` used by the wider sessiond startup path.

Risks:
- `init_thread_state()` returns `0` even on success path after `goto end`; failure path returns `-1`, so callers depend on that convention being preserved.
- Poll-set size is fixed to 5 initial fds; dynamic tracer/client fds are added later, so correctness depends on `lttng_poll` growth semantics.
- Errors in many handlers are treated as fatal and tear down the whole thread.

Study notes:
- The loop’s fd classification order matters: known infrastructure fds are matched first, unknown fds are assumed to be client sockets.
- `fd_is_event_notification_source()` is linear over a list, not hash-based.
