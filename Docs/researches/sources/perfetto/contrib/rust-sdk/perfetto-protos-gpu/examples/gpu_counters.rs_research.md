# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/examples/gpu_counters.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/examples/gpu_counters.rs`
Example custom data source that emits GPU counter packets. It manually decodes `GpuCounterConfig` from raw protobuf bytes with `PbDecoder`, stores per-instance state in `Arc<Mutex<[Option<InstanceState>; 8]>>`, and periodically writes `GpuCounterEvent` plus descriptors when requested. Risks: malformed protobufs `panic!`, the instance table is fixed to 8 entries, and descriptor emission/state coordination is simplistic example code rather than hardened production logic.
