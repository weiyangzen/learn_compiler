# Research: sources/lttng-modules/src/lttng-probes.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-probes.c`
Purpose: global registry for tracepoint-style probe providers and their event descriptors.

Important symbols/configuration: `_probe_list` stores active providers; `lazy_probe_init` defers provider registration; `lttng_kernel_probe_register/unregister()` are exported; `lttng_event_desc_get/put()` manage module refs for event descriptors; seq-file ops expose a tracepoint list view.

Dependencies: `sessions_mutex` from `lttng-events.c`, pending-event fixup hooks, provider descriptor structures, and generated enum sorting initialization.

Integration role: when sessions/enablers request tracepoint events by name or glob, this registry is searched for matching descriptors. Lazy registration allows modules to register while active sessions trigger immediate fixup.

Risks: lookup is linear over providers and events; provider naming convention is enforced at runtime, and violations only warn/skip robustness expectations; correctness of lazy fixup depends on `lazy_nesting` preventing re-entrancy.

Study notes: `lttng_get_probe_list_head()` is not a trivial getter; it can mutate state by flushing lazy providers first.
