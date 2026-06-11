# Research: sources/lttng-modules/src/lttng-tracepoint.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/lttng-tracepoint.c`
LTTng’s tracepoint adaptation layer. It keeps a name-hashed registry of kernel tracepoints and LTTng probe subscribers so probes can survive tracepoint/module load ordering.

Important symbols:
`struct tracepoint_entry` maps a tracepoint name to a `struct tracepoint *`, refcount, and probe list.
`lttng_tracepoint_probe_register()`/`unregister()` manage logical subscriptions and call kernel `tracepoint_probe_register()` when the underlying tracepoint is present.
`lttng_tracepoint_coming()`/`going()` react to tracepoint-containing modules entering/leaving.
`lttng_tracepoint_init()` seeds the table from built-in kernel tracepoints and registers the module notifier.

Dependencies and integration:
Uses a private mutex and a hash table keyed by `jhash(name, ...)`. Integrates with both built-in tracepoints (`for_each_kernel_tracepoint`) and module tracepoints via `register_tracepoint_module_notifier()`.

Risks/study notes:
Refcounting is subtle: one count tracks tracepoint presence plus probe registrations, so lifecycle bugs could leak table entries or remove them too early. `remove_tracepoint()` assumes no remaining probe list users. The comments document lock nesting expectations with kernel tracepoint locks; this is the main deadlock-avoidance contract.
