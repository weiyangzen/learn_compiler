# Research: sources/lttng-tools/src/bin/lttng-sessiond/notification-thread-internal.hpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/notification-thread-internal.hpp`

Purpose: internal data model and helper API for the sessiond notification thread: sessions/channels indexed in lock-free hash tables, notification clients, and event-notifier payload transport.

Important symbols/configuration:
- `channel_key`: `(key, domain)` identity for channel-scoped maps.
- `session_state_sample`: last sampled session state, including rotation status/location.
- `session_info`: refcounted session record with weak backrefs to `channels_ht`, per-session trigger list, and RCU reclamation.
- `channel_info`: owns a ref on `session_info`; session only keeps weak channel refs.
- `notification_client_list`: mutex + `urcu_ref` guarded subscriber list per condition; explicitly documents limited cross-thread safety with the action executor.
- `notification_client`: per-client protocol state, inbound/outbound buffering, validation flags, and “fatal communication error” state.
- `lttng_event_notifier_notification_*`: ownership-taking wrapper for tracer event notifier payloads.
- `notification_client_list_send_evaluation()`: fanout point from evaluated trigger to subscribed clients.

Dependencies:
- Public thread state in `notification-thread.hpp`.
- Notification protocol types from `lttng/notification/channel-internal.hpp`.
- RCU/lock-free hash tables via `urcu`.
- `lttng_payload`, credentials, sockets.

Integration role:
- Bridges trigger evaluation, notification fanout, and client lifecycle handling.
- Encodes the ownership model used by `notification-thread.cpp` and likely command/event handlers in sibling files.

Risks:
- Concurrency contract is intentionally narrow; misuse outside documented locking/refcount pattern is dangerous.
- Client outbound path drops notifications if a command reply is already buffered.
- Heavy reliance on weak references means destruction ordering matters.

Study notes:
- Read this alongside `notification-thread.hpp`: this file explains object ownership, while the other explains thread-wide indices.
- The comments around `notification_client_list` are the key to understanding the executor/main-thread interaction.
