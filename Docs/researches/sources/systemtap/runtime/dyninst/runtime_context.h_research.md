# Research: sources/systemtap/runtime/dyninst/runtime_context.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/runtime_context.h`
Manages dyninst per-thread/per-context execution slots using shared-memory contexts plus thread-local `tls_context`, including allocation, acquisition, release, and stuck-context diagnostics. It integrates probe entry/exit with transport/stat per-context data. Risks are contention/stall behavior, limited fairness, and shutdown waiting that can only diagnose via stored `probe_index` because raw probe-point pointers are not cross-process safe.
