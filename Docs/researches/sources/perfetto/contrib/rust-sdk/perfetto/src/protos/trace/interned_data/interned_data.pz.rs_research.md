# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/protos/trace/interned_data/interned_data.pz.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/protos/trace/interned_data/interned_data.pz.rs`
This manually limited binding exposes selected `InternedData` entries such as categories, names, source locations, log bodies, histogram names, and debug-annotation strings. It depends on profiling and track-event schema fragments and is attached to `TracePacket` for dictionary/interning workflows. Study it alongside `TraceContext::with_incremental_state`; the main risk is partial coverage, so adding new interned payload types requires manual schema expansion.
