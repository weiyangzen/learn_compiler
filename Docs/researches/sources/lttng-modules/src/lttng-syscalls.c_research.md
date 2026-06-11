# Research: sources/lttng-modules/src/lttng-syscalls.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/lttng-syscalls.c`
Core syscall instrumentation runtime for LTTng kernel modules. It wires `sys_enter`/`sys_exit` tracepoints to per-session/per-notifier/per-counter dispatch tables, creates syscall events on demand from generated syscall metadata tables (`sc_table`, `compat_sc_table`, exit variants), maintains ABI-aware enable bitmaps/refcounts in `struct lttng_syscall_filter`, exposes a seq-file syscall inventory, and returns active syscall masks to user space.

Important symbols:
`syscall_entry_event_probe()`/`syscall_exit_event_probe()` are the fast-path dispatchers.
`lttng_syscall_event_enabler_create_event()` materializes recorder/notifier/counter events from syscall descriptors.
`lttng_event_enabler_create_syscall_events_if_missing()` lazily allocates dispatch/filter tables and registers `sys_enter`/`sys_exit`.
`lttng_syscall_filter_enable_event()`/`disable_event()` connect events to dispatch lists and bitmap state.
Unknown syscalls are handled through dedicated `__event_probe__*unknown` descriptors and dispatch lists.

Dependencies and integration:
Heavy dependence on generated tracepoint/syscall descriptor tables and internal LTTng event/enabler types. ABI handling is split between native, compat, and x32-rejection paths. Since kernel v6.13 syscall probes may run with preemption enabled, the file explicitly guards ring-buffer accesses with `guard(preempt_notrace)()`.

Risks/study notes:
The dispatcher is performance-sensitive and assumes `entry->event_func` signatures match `nrargs`; mismatches would be catastrophic. `get_syscall_name()` computes a stripped name but the result is currently unused in filter helpers, hinting at legacy or incomplete logic. Allocation/error rollback in `lttng_event_enabler_create_syscall_events_if_missing()` is partial: repeated failures can leave some tables allocated until destroy. The wildcard-all path changes semantics via `syscall_all_entry/exit`, so unknown-syscall events only exist for `*` name matching.
