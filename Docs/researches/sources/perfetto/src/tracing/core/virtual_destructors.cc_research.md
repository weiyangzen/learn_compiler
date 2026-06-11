# Research: sources/perfetto/src/tracing/core/virtual_destructors.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/core/virtual_destructors.cc`
Purpose: centralizes out-of-line destructor definitions for tracing interfaces to satisfy `-Wweak-vtables`. It also provides a default no-op `Consumer::OnSessionCloned()`.

Important symbols/config: destructors for `Consumer`, `Producer`, `TracingService`, endpoints, `SharedMemory`, `SharedMemory::Factory`, and `SharedMemoryArbiter`. Dependencies are interface headers plus `tracing_service_state.gen.h`.

Integration notes: this file has no runtime logic beyond vtable anchoring. It matters for link/build hygiene, especially in mixed targets where pure-virtual interfaces are widely referenced.
