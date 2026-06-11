# Research: sources/lttng-tools/src/bin/lttng-relayd/connection.cpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/connection.cpp`
Purpose: manages relay connection lifetime, lookup, protocol state, and deferred destruction. Important symbols: `connection_get()`, `connection_get_by_sock()`, `connection_reset_protocol_state()`, `connection_create()`, `connection_put()`, `connection_ht_add()`, `connection_set_session()`, plus internal `rcu_free_connection()`/`connection_release()`. Depends on URCU refs and read locks, relay connection/session/viewer-session structures, hash tables, dynamic buffers, and socket wrappers. Integration role: core ownership layer between socket acceptance, protocol parsing state machines, and associated relay/viewer sessions. Risks/study notes: reference counting and RCU deletion are correctness-critical; `connection_reset_protocol_state()` mixes control/data state members and deserves close review when debugging protocol handling.
