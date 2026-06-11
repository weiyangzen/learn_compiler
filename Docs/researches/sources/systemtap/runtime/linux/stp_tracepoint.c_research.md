# Research: sources/systemtap/runtime/linux/stp_tracepoint.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/stp_tracepoint.c`
- Implements a compatibility layer for kernel tracepoint registration when direct string-based helpers are unavailable.
- Maintains a hash table `tracepoint_table` of `tracepoint_entry` objects keyed by tracepoint name, each holding a live `struct tracepoint *`, a refcount, and a list of registered `(func,data)` probes.
- Public entry points: `stp_tracepoint_probe_register()` and `_unregister()`. Startup/shutdown: `stp_tracepoint_init()` enumerates built-in tracepoints and registers a module notifier; `stp_tracepoint_exit()` unregisters and sanity-checks table emptiness.
- Module integration: notifier callbacks `stp_tracepoint_coming/going` dynamically attach/detach stored probe callbacks as modules with tracepoints load and unload.
- Risks/study notes: refcount tracks both name-table residency and live tracepoint presence, so correctness depends on balanced updates across multiple paths. Duplicate tracepoint names across modules are only logged.
