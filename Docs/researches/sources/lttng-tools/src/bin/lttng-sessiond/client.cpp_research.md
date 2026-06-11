# Research: sources/lttng-tools/src/bin/lttng-sessiond/client.cpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/client.cpp`
- Purpose: implements the main sessiond client command thread, command decoding/dispatch, consumer spawning, permission checks, and reply serialization.
- Important symbols: `process_client_msg()` is the core dispatcher: it validates command ids, decides whether a domain/session/consumer is needed, lazily creates kernel/UST sessions and consumer sockets, deserializes complex payloads (`receive_lttng_trigger`, `receive_lttng_event`, `receive_lttng_event_context`, `receive_lttng_error_query`), executes `cmd_*` handlers, and serializes replies into `cmd_ctx.reply_payload`; `thread_manage_clients()` accepts Unix-socket clients, retrieves peer creds, wraps `process_client_msg()` in extensive exception-to-error-code translation, and sends the final reply; `spawn_consumerd()`/`start_consumerd()` fork+exec consumer daemons and launch consumer management threads.
- Dependencies: almost every control-plane subsystem: agent support, clear/rotation/save commands, kernel and UST orchestrators, notification/trigger support, dynamic payload/buffer utilities, comm protocol structs, credentials helpers, and global configuration/state.
- Integration role: this is the primary external RPC entry point for `lttng` CLI/lib clients into sessiond, and the place where many subsystem contracts meet.
- Risks: very high complexity and branching; correctness depends on lock ordering between session list locks, session refs, and RCU state. Command handlers can assume ownership of sockets/payloads in special cases. Security-sensitive group membership checks and peer credential handling are here.
- Study notes: track three layers when reading: command framing/reply building, resource preconditions (session/domain/consumer), then command-specific `cmd_*` execution. The exception translation table at the bottom is a compact map from internal C++ failures to stable public error codes.
