# Research: sources/perfetto/src/profiling/memory/client.h

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/client.h`
- Purpose: declares the thread-safe client API used by hooks to report sampled malloc/free activity to heapprofd.
- Important symbols: `StackRange`; `Client::CreateAndHandshake`, `ConnectToHeapprofd`, `RecordMalloc`, `RecordFree`, `RecordHeapInfo`; `sequence_number_` is per-heap and sized from `ClientConfiguration{}.heaps`.
- Dependencies: `UnixSocketRaw`, `SharedRingBuffer`, `Sampler` config types, `UnhookedAllocator`, `wire_protocol.h`, optional RISC-V `unwindstack::ArchEnum`.
- Integration role: the header documents a key invariant: this class should avoid heap allocations because destruction may re-enter hooked `free`.
- Risks: public constructor exists only for `allocate_shared`; misuse outside `CreateAndHandshake` bypasses handshake invariants. `IsConnected` is a control-socket probe, not a full session-health guarantee.
- Study notes: the exposed adaptive-sampling getters are used by `client_api.cc` to dynamically increase sampling intervals when shared memory becomes pressured.
