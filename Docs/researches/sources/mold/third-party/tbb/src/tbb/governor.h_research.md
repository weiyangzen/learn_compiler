# Research: sources/mold/third-party/tbb/src/tbb/governor.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/governor.h`
- Purpose: declaration of the central runtime governor singleton-like class.
- Important symbols: `governor`, static TLS `theTLS`, RML factory handle, CPU feature flags, thread-data accessors, init/terminate entry points.
- Dependencies: `rml_tbb.h`, `misc.h`, `tls.h`.
- Integration role: gives the rest of the runtime a single access path for per-thread scheduler state, default hardware/page sizing, and runtime feature checks.
- Risks: interface assumes lazy auto-init on first `get_thread_data()`; callers must respect that `terminate_external_thread()` is meaningful only for external-thread state.
