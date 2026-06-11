# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-registry.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-registry.cpp`
- Purpose: implements core UST registry utilities for trace-class creation, enum materialization, event destruction, and equality semantics.
- Important symbols: `mappings_from_ust_ctl_entries()` compacts ABI enum entries into internal mapping sets; `registry_typed_enum` constructor stores shared mappings; `ust_stream_class_destroy_event()` removes an event from a channel hash table and schedules RCU destruction; `ust_trace_class_per_uid_create()` / `_per_pid_create()` are exception-to-nullptr factory wrappers.
- Dependencies/integration: bridges UST ABI enum entry arrays to internal `typed_enumeration_type`; depends on `ust-event-class`, `ust-trace-class-pid/uid`, notification thread linkage, and RCU/hashtable utilities.
- Risks/study notes: enum equality explicitly ignores `id`, allowing pre-id structural deduplication; factories log and return `nullptr` on exception instead of propagating; explicit template instantiations prevent accidental incomplete instantiation from headers.
