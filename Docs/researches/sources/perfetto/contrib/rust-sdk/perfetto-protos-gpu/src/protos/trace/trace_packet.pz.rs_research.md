# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/trace_packet.pz.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/trace_packet.pz.rs`
Manual extension of the base `TracePacket` with GPU payload fields. It wires packet IDs to `GpuCounterEvent`, `GpuRenderStageEvent`, `VulkanMemoryEvent`, `GpuLog`, `VulkanApiEvent`, `GpuMemTotalEvent`, `GpuInfo`, and `GenericGpuFrequencyEvent`, and exports a prelude extension trait. This is the main integration seam that lets GPU crates add packet writers on top of the base SDK’s `TracePacket`.
