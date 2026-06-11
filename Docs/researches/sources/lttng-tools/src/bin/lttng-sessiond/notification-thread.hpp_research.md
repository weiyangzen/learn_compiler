# Research: sources/lttng-tools/src/bin/lttng-sessiond/notification-thread.hpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/notification-thread.hpp`

Purpose: public internal interface and full state description for the notification thread.

Important symbols/configuration:
- `notification_thread_handle`: command queue eventfd/list/lock plus consumer monitoring pipe fds and a startup semaphore.
- `notification_thread_state`: all runtime indices:
  - `client_socket_ht`, `client_id_ht`
  - `channel_triggers_ht`, `session_triggers_ht`
  - `channel_state_ht`
  - `notification_trigger_clients_ht`
  - `channels_ht`, `sessions_ht`
  - `triggers_ht`, `triggers_by_name_uid_ht`, `trigger_tokens_ht`
  - tracer event source list
  - `action_executor *executor`
  - `restart_poll`
- Long comment documents lifecycle effects for channel/session creation/destruction, trigger registration/unregistration, client subscription management, and tracer event source registration.

Dependencies:
- `action-executor.hpp`, `thread.hpp`, `common/pipe.hpp`, `urcu`.
- Trigger/notification domain types from liblttng.

Integration role:
- Defines the contract consumed by command/event handling helpers and the rotation thread’s command submissions via `notification_thread_handle`.

Risks:
- `sessions_ht` does not own `session_info`; ownership is indirect through channels. That is subtle and easy to misuse.
- Comments enumerate event numbers with minor numbering inconsistencies; semantics are clearer than numbering.

Study notes:
- This header is the best overview of notification subsystem architecture.
- The `restart_poll` comment explains why one handler consuming another fd’s state would otherwise invalidate the current poll batch.
