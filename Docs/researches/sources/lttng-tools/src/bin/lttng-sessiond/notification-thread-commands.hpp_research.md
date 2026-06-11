# Research: sources/lttng-tools/src/bin/lttng-sessiond/notification-thread-commands.hpp

Source group: `group-007320-fc6f6e1cc371`
Grouped report: `Docs/researches/groups/group-007320-fc6f6e1cc371_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/notification-thread-commands.hpp`
- Purpose: declares the command protocol and payload structures shared between notification-thread clients inside sessiond.
- Important symbols: `notification_thread_command_type` enumerates all internal operations; `notification_thread_command` stores queue linkage, tagged union parameters, union replies, optional completion waker, reply code, and async flag.
- Parameter surface: commands cover trigger register/unregister/get/list, session add/remove, channel add/remove, rotation ongoing/completed, tracer event source add/remove, client communication updates, and quit.
- Data model details: channel commands pass `{ session.id, channel.name, channel.domain, channel.key, channel.capacity }`; session rotation completed keeps a weak `location` pointer in the command payload; list/get replies return owned trigger collections or trigger references.
- Concurrency/integration role: the optional `command_completed_waker` is what enables the blocking request/reply pattern implemented in the `.cpp`; callers treat these APIs as thread-safe control-plane hooks into the notification worker.
- Risks: many fields are raw pointers (`const char *`, trigger pointers, location pointer), so validity/lifetime contracts are external and must be respected by callers and command execution timing.
- Study notes: the union layout is the reference for what `handle_notification_thread_command()` in the events file expects to consume for each enum tag.
