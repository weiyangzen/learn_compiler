# Research: sources/lttng-ust/src/lib/lttng-ust-tracepoint/tracepoint.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-tracepoint/tracepoint.c`
Core tracepoint runtime: maintains hash tables of registered tracepoints and callsites, updates probe arrays under a mutex, frees old probe arrays after RCU grace periods, detects incompatible older soname ABIs, registers/unregisters instrumented modules, and exposes destructor-control wrappers. Important symbols include `tracepoint_table`, `callsite_table`, `tracepoint_mutex`, `lttng_ust_tracepoint_provider_register/unregister`, `lttng_ust_tracepoint_module_register/unregister`, and the release queues; risk/study note: signature mismatches only warn and disable attachment, global locking can become a contention point, and disabling destructors intentionally leaks runtime state until process exit.
