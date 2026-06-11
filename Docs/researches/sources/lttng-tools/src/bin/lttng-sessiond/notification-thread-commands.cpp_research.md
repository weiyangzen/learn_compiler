# Research: sources/lttng-tools/src/bin/lttng-sessiond/notification-thread-commands.cpp

Source group: `group-007320-fc6f6e1cc371`
Grouped report: `Docs/researches/groups/group-007320-fc6f6e1cc371_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/notification-thread-commands.cpp`
- Purpose: synchronous/asynchronous command submission layer for the notification thread plus simple event-notifier notification allocation helpers.
- Queueing model: `run_command_wait()` pushes a stack-allocated `notification_thread_command` onto `handle->cmd_queue`, wakes the thread through `event_fd`, then blocks on a waiter; `run_command_no_wait()` heap-copies the command, marks it async, and returns immediately.
- Important wrappers: `notification_thread_command_*` functions populate typed union fields and forward through `run_command_wait()` for trigger registration, session/channel add/remove, session rotation state, tracer event sources, trigger listing, quit, and trigger lookup.
- Data ownership details: register-trigger takes a reference with `lttng_trigger_get()`, session-rotation-completed transfers ownership of `location`, and `lttng_event_notifier_notification_create()` takes ownership of the payload buffer if provided.
- Integration role: this is the only visible API used by other subsystems to mutate notification-thread state without exposing internal hashtables or poll-loop details. The modules orchestrator directly depends on `notification_thread_command_add_channel()` / `remove_channel()`.
- Error behavior: write failures on the queue event fd remove the command from the queue and return generic failure; most wrappers collapse transport failure to `LTTNG_ERR_UNK`, leaving richer status to the notification thread reply code.
- Risks: `notification_thread_command_copy()` does a raw assignment copy of the command struct, including pointer-valued union fields and optionals; that is fine for current usage but means async commands rely on the pointed-to data remaining valid or being intentionally transferred.
- Study notes: pair this with `notification-thread-events.cpp`; this file only enqueues commands, while the other file defines what each command actually does.
