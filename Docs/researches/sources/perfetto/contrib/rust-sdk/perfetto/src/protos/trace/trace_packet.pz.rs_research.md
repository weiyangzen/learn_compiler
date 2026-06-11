# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/protos/trace/trace_packet.pz.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/protos/trace/trace_packet.pz.rs`
This manually scoped `TracePacket` binding exposes the core packet fields the SDK currently needs, including timestamps, sequence metadata, `track_event`, `track_descriptor`, `interned_data`, `clock_snapshot`, `extension_descriptor`, and a `for_testing` field. It is central to `TraceContextBase::add_packet()` and to most decode tests. Because it is intentionally incomplete, unsupported packet fields are invisible to Rust code unless manually added, and its `sequence_flags` are currently modeled as a raw `u32` rather than typed enum setters.
