# Research: sources/mold/third-party/tbb/src/tbb/governor.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/governor.cpp`
- Purpose: runtime bootstrap/teardown coordinator for TLS, RML server selection, external thread attachment, topology binding, and scheduler-handle finalization.
- Important symbols: `governor::acquire_resources`, `release_resources`, `init_external_thread`, `auto_terminate`, `create_rml_server`, `get`, `finalize`, `system_topology::*`.
- Dependencies: `governor.h`, `threading_control.h`, `main.h`, `thread_data.h`, `market.h`, `arena.h`, `dynamic_link.h`, `concurrent_monitor.h`, `task_dispatcher.h`, public `task_group`, `global_control`, `info`.
- Integration role: this is the main glue between one-time init, per-thread scheduler state, optional TBBbind loading, and exported scheduler-handle APIs.
- Configuration: many OS-specific branches for stack discovery, TLS destructors, dynamic loading, and arena binding (`__TBB_ARENA_BINDING`).
- Risks: external-thread lifecycle is subtle; `finalize()` can throw `unsafe_wait` depending on concurrent state; topology loading depends on optional shared objects and weak symbols with stub fallback.
- Study notes: TBBbind loading prefers `tbbbind_2_5`, then `tbbbind_2_0`, then legacy `tbbbind`; absent library yields one dummy NUMA node/core type.
