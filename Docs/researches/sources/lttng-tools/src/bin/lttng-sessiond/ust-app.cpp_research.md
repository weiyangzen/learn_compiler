# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app.cpp

Source group: `group-007323-dfbabbccc6fc`
Grouped report: `Docs/researches/groups/group-007323-dfbabbccc6fc_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app.cpp`
Purpose: core sessiond-side lifecycle manager for traced UST applications. It owns registration/unregistration flows, per-app hash tables, owner-id allocation/reclamation, notify-socket handling, event notifier rule synchronization, metadata pushing, and app-side schema registration callbacks for channels/events/enums.

Important symbols/configuration: `ust_app_ht`, `ust_app_ht_by_sock`, `ust_app_ht_by_notify_sock`, `ust_app_ht_by_owner_id` are the global lookup tables; `pending_owner_id_reclamations` delays reuse of 32-bit owner IDs until consumer acks reclamation; `owned_locked_trace_class` and `get_locked_trace_class()` couple shared ownership with mutex locking for metadata/trace-class safety; `ust_app_create()`, `ust_app_add()`, `ust_app_unregister()`, `ust_app_unregister_by_socket()`, `ust_app_clean_list()` define the main app lifetime; `ust_app_recv_notify()` dispatches ABI notify commands; `ust_app_push_metadata()` is the critical consumer metadata bridge and explicitly drops the trace-class lock around `consumer_push_metadata()` to avoid lock inversion.

Dependencies/integration: heavily tied to liblttng-ust control ABI (`lttng_ust_ctl_*`), URCU/hash-table primitives, `ust::app_command_socket`, `ust::app_session::get_trace_class()`, the notification thread, consumer daemons, and `ust::domain_orchestrator::on_app_departure()`. The notify handlers also depend on `app.objd_registry` to resolve UST object descriptors back to app sessions/channels without session-lock lookups.

Risks: concurrency is the main hazard. Correctness depends on RCU grace periods before closing sockets/freeing app state, reference-counted `ust_app_get()/put()`, and strict lock ordering between session list locks, session locks, trace-class locks, command socket locks, and consumer socket locks. Owner-id allocation uses a static 32-bit counter plus hash-table uniqueness; wraparound is handled but still a rare edge. Metadata push allows overlap/out-of-order fragments and marks metadata closed on failure, so consumer/session races are deliberately tolerated but complex.

Study notes: read this with `ust-app.hpp`, `ust-domain-orchestrator.cpp`, and `ust-consumer.cpp` open. The most important conceptual split is command socket for sessiond→app RPCs, notify socket for app→sessiond schema publication, and consumer socket for sessiond→consumer data-plane setup. The cleanup path is intentionally deferred: socket hash removal drops the last app ref, which enqueues async unregister/destroy work, which then schedules `call_rcu()` teardown.
