# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app.hpp

Source group: `group-007323-dfbabbccc6fc`
Grouped report: `Docs/researches/groups/group-007323-dfbabbccc6fc_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app.hpp`
Purpose: public sessiond-side declaration of UST application state and APIs. It defines the `ust::app` object shape, registration message abstraction, event notifier rule record, global hash table externs, and build-time stubs when liblttng-ust control support is absent.

Important symbols/configuration: `ust_register_msg` normalizes registration payloads and maps raw socket type to `CMD`/`NOTIFY`; `ust_app_event_notifier_rule` stores trigger ref, token, filter, exclusion, and delayed RCU free state; `lttng::sessiond::ust::app` carries refcount, sockets, ABI/version, object-descriptor registry, owner ID, event notifier resources, and per-app notifier-rule hash table; `ctl_field_quirks()` is ABI-dependent compatibility logic.

Dependencies/integration: includes the app command socket wrapper, app-session types, trace-class types, UST field quirks, consumer declarations, and event-notifier error-accounting support. The formatter specialization is used for structured logging throughout the implementation. `#ifdef HAVE_LIBLTTNG_UST_CTL` splits full runtime behavior from no-UST stubbed builds.

Risks: this header exposes many lifetime-sensitive fields directly, so invariants live mostly in `.cpp` code rather than through encapsulation. Several members are raw pointers or raw hash table nodes, meaning correct ownership depends on teardown ordering and RCU discipline outside the type itself.

Study notes: `app` is the crossroad object for almost every UST path. The most useful fields to track while reading the implementation are `ref`, `command_socket`, `notify_sock`, `objd_registry`, `owner_id_n`, and `event_notifier_group`.
